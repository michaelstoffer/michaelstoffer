---
title: "Stop Laravel HTTP Fakes from Hiding Broken Requests"
excerpt: A green HTTP client test can still send the wrong request. Combine narrow fakes, stray-request prevention, and request assertions to make integration failures visible.
cover: /media/blog/laravel-http-fake-contracts/cover.webp
published_at: "2026-12-30 08:00:00 -0500"
modified_at: "2026-12-30 08:00:00 -0500"
status: published
tags: ["Laravel", "PHP", "Testing", "Maintainability"]
---

An integration test returns the expected product name. Then a refactor changes the request from `GET` to `POST`, and the test still passes. The fake supplied a plausible response without checking the request that earned it.

When maintaining an HTTP integration, give the test three separate jobs: restrict which URLs receive fake responses, inspect the request the application sends, and exercise failures as well as success. Each catches a different mistake.

These examples were verified with this repository's Laravel 13.48.0 dependencies on PHP 8.4.29. They use an illustrative catalog service, a reserved example domain, and a dummy token. No provider account or network access is needed.

## Start with a small, visible boundary

Create `app/Services/CatalogClient.php`:

```php
<?php

namespace App\Services;

use Illuminate\Http\Client\Response;
use Illuminate\Support\Facades\Http;

final class CatalogClient
{
    public function __construct(
        private readonly string $baseUrl,
        private readonly string $token,
    ) {}

    public function find(string $sku): Response
    {
        return Http::baseUrl($this->baseUrl)
            ->acceptJson()
            ->withToken($this->token)
            ->connectTimeout(2)
            ->timeout(5)
            ->get('/v1/items/'.rawurlencode($sku))
            ->throw();
    }
}
```

The constructor makes the destination and token explicit. In application code, supply them from trusted configuration through your service binding; the test will pass fixed values. Keep credentials out of source control.

The return type deliberately leaves response mapping outside this example. A real catalog boundary should also decide how to validate the provider's payload and translate it into application data. A successful status alone does not establish a valid item.

The `throw()` call is a policy choice: this client propagates HTTP errors. A caller might translate those into a domain error or a user-facing retry option. Laravel's [error-handling documentation](https://laravel.com/php/docs/13.x/http-client#error-handling) explains that ordinary client calls do not automatically throw for 4xx or 5xx responses.

## Give every test a closed network boundary

Create `tests/Feature/CatalogClientTest.php` with this setup, then append the tests below. It assumes Pest is bound to `Tests\TestCase` for feature tests in `tests/Pest.php`.

```php
<?php

use App\Services\CatalogClient;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request;
use Illuminate\Http\Client\RequestException;
use Illuminate\Http\Client\StrayRequestException;
use Illuminate\Support\Facades\Http;

beforeEach(function () {
    Http::preventStrayRequests();
});
```

Laravel documents [`preventStrayRequests()`](https://laravel.com/php/docs/13.x/http-client#preventing-stray-requests) as rejecting HTTP client requests without a corresponding fake. That makes a missing fixture visible instead of letting the test contact a service.

There is a useful limit to understand: a catch-all fake is still a corresponding fake. This passing test demonstrates the hole:

```php
it('shows that a catch-all fake accepts an unrelated URL', function () {
    Http::fake([
        '*' => Http::response(['name' => 'Desk lamp']),
    ]);

    $response = Http::post('https://unrelated.example/wrong-path');

    expect($response->json('name'))->toBe('Desk lamp');
});
```

The guard is enabled, but nothing is unmatched. The same issue applies to a bare `Http::fake()`, which installs a default response callback. Laravel's version-pinned [`Factory::fake()` implementation](https://github.com/laravel/framework/blob/v13.48.0/src/Illuminate/Http/Client/Factory.php) makes that behavior explicit.

Use the catch-all test as a teaching probe. It is not a useful success test for the catalog client.

## Specify the URL and assert the outgoing request

For a lookup, fake only the URL that this scenario needs:

```php
it('sends the catalog lookup contract', function () {
    Http::fake([
        'https://catalog.example/v1/items/LAMP-1' => Http::response([
            'sku' => 'LAMP-1',
            'name' => 'Desk lamp',
        ]),
    ]);

    $client = new CatalogClient('https://catalog.example', 'test-token');

    expect($client->find('LAMP-1')->json())->toBe([
        'sku' => 'LAMP-1',
        'name' => 'Desk lamp',
    ]);

    Http::assertSent(fn (Request $request) => $request->method() === 'GET'
        && $request->url() === 'https://catalog.example/v1/items/LAMP-1'
        && $request->hasHeader('Accept', 'application/json')
        && $request->hasHeader('Authorization', 'Bearer test-token')
    );

    Http::assertSentCount(1);
});
```

The fixture and assertions are intentionally independent of the client's URL-building code. Reusing the same URL builder on both sides would let the same mistake define both the request and its expected value.

A URL fake does not require a particular HTTP method or authorization header. The request assertion checks those. The count assertion matters too: finding one matching request does not rule out a second, unnecessary call. Laravel's [request-inspection API](https://laravel.com/php/docs/13.x/http-client#inspecting-requests) supports both checks.

Changing `/v1/items/` to `/v2/items/` should now fail at the fake boundary. Changing `get()` to `post()` should fail the method assertion even though the URL still matches. Removing the token should fail the header assertion. Those are concrete ways to check whether this test protects the intended behavior.

You can also keep a small guard test when establishing the suite convention:

```php
it('rejects a URL without a fake', function () {
    Http::fake([
        'https://catalog.example/v1/items/LAMP-1' => Http::response(),
    ]);

    expect(fn () => Http::get('https://catalog.example/v2/items/LAMP-1'))
        ->toThrow(StrayRequestException::class);
});
```

The version-pinned [`PendingRequest` stub handler](https://github.com/laravel/framework/blob/v13.48.0/src/Illuminate/Http/Client/PendingRequest.php) explains the distinction: it uses a matching stub response, and consults the stray-request policy when none is available. Narrow fixtures give that guard something meaningful to reject.

## Make the failure tests exercise the client

For HTTP failures, return a real fake response with an error status and let the client's `throw()` make the decision:

```php
it('propagates HTTP failures', function (int $status) {
    Http::fake([
        'https://catalog.example/v1/items/LAMP-1' => Http::response([
            'message' => 'Lookup failed',
        ], $status),
    ]);

    $client = new CatalogClient('https://catalog.example', 'test-token');

    expect(fn () => $client->find('LAMP-1'))
        ->toThrow(RequestException::class);
})->with([404, 503]);
```

If the fake throws the final exception itself, removing `throw()` from the client could leave the test green. Returning an error response makes the test sensitive to that removal. Here 404 and 503 both propagate; an integration that treats a missing item as an ordinary result needs a different policy and corresponding assertions.

A connection failure is a separate case because there is no HTTP response to inspect. Use Laravel's documented [`failedConnection()` fake](https://laravel.com/php/docs/13.x/http-client#faking-responses):

```php
it('propagates a connection failure', function () {
    Http::fake([
        'https://catalog.example/v1/items/LAMP-1' => Http::failedConnection(),
    ]);

    $client = new CatalogClient('https://catalog.example', 'test-token');

    expect(fn () => $client->find('LAMP-1'))
        ->toThrow(ConnectionException::class);
});
```

This verifies exception propagation through the wrapper. It does not simulate elapsed time or prove that the two-second connection limit works against a real network. The timeout values in the example are illustrative budgets, not recommendations for every provider.

## Know what the passing suite establishes

Run the file with `php artisan test --compact tests/Feature/CatalogClientTest.php`. Including the teaching probes, the examples above produce six passing test cases. During verification, changing the path, method, token, or error policy made the relevant checks fail.

These tests establish expectations for requests issued through Laravel's `Http` client and the fake responses supplied here. They do not check a provider's current schema, real authentication, TLS, redirects, latency, or availability. Code using another HTTP client is outside this fake boundary. Add separately controlled integration checks where those properties matter.

For the next integration refactor, choose one important request and make its destination, method, credentials, count, and failure policy observable. A fixture that can reject the wrong request gives a green test a much more useful meaning.
