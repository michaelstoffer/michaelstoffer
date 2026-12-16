---
title: "Test the Commit Boundary Before You Queue Laravel Work"
excerpt: A queued job can outrun the transaction that created its data. Make the commit boundary explicit, test rollback behavior, and understand the delivery gap that remains.
cover: /media/blog/laravel-queue-after-commit/cover.webp
published_at: "2026-12-16 08:00:00 -0500"
modified_at: "2026-12-16 08:00:00 -0500"
status: published
tags: ["Laravel", "PHP", "Testing", "Maintainability"]
---

A request writes a record and queues work that needs it. Both lines look correct. The failure appears when a worker reaches the job before the request commits: the data the worker expects may not be visible yet.

That timing deserves an explicit contract and a test. The important question is when work becomes eligible to run, rather than how many seconds it usually takes a worker to pick it up.

With this site's dependencies moving through Laravel 13 updates, this is a useful maintenance boundary to pin down. The examples below were verified on Laravel 13.46.0 and PHP 8.4.28. They use a small test probe instead of a fictional production incident or a real external service.

## Put the dependency on the dispatch

Laravel documents the race in [jobs and database transactions](https://laravel.com/php/docs/13.x/queues#jobs-and-database-transactions). For work that depends on committed data, chain `afterCommit()` onto the dispatch:

```php
DB::transaction(function () {
    DB::table('commit_probes')->insert(['value' => 'ready']);

    CaptureCommitProbe::dispatch()->onConnection('sync')->afterCommit();
});
```

Here `commit_probes` is a demonstration table and `CaptureCommitProbe` is the test job defined below. The explicit `sync` connection makes execution observable without a background worker; use your application's intended queue connection for actual background work.

The job should wait while the transaction is open, run after a successful commit, and be discarded on rollback. Without an open transaction, there is nothing to wait for.

Laravel also supports an `after_commit` connection option. Consider that when waiting is the policy for a whole queue connection; a per-dispatch call makes a particular dependency visible at its call site. Check the selected connection's configuration rather than assuming its default.

A fixed delay is a weak substitute for this contract. It expresses a guess about transaction duration. A slow database can outlast the guess, and a rollback still means the underlying operation did not happen.

## Observe execution, not just dispatch intent

Queue fakes are useful for asserting that application code requested a job. For this example, we want to observe execution relative to a transaction, so we deliberately keep the real synchronous driver. Laravel's installed [`SyncQueue` implementation](https://github.com/laravel/framework/blob/v13.46.0/src/Illuminate/Queue/SyncQueue.php) routes after-commit jobs through its transaction manager.

Create `tests/Feature/CommitBoundaryTest.php` with the following setup. It assumes the usual Pest binding to `Tests\TestCase` in `tests/Pest.php`.

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\DB;

class CaptureCommitProbe implements ShouldQueue
{
    use Queueable;

    public static array $observed = [];

    public function handle(): void
    {
        self::$observed[] = [
            'level' => DB::transactionLevel(),
            'value' => DB::table('commit_probes')->value('value'),
        ];
    }
}

beforeEach(function () {
    config([
        'database.default' => 'sqlite',
        'database.connections.sqlite.database' => ':memory:',
        'queue.connections.sync' => [
            'driver' => 'sync',
            'after_commit' => false,
        ],
    ]);

    DB::purge('sqlite');
    DB::statement('CREATE TABLE commit_probes (value TEXT NOT NULL)');
    CaptureCommitProbe::$observed = [];
});
```

This fixture creates a fresh in-memory SQLite database. It needs neither application migrations nor a queue server, and it cannot write into your normal database. The static array is a test observation mechanism, not storage to use in a real job.

Keep this dedicated test outside `RefreshDatabase` or `DatabaseTransactions` wrapping. Laravel has a [special transaction manager for transaction-wrapped tests](https://github.com/laravel/framework/blob/v13.46.0/src/Illuminate/Foundation/Testing/DatabaseTransactionsManager.php); this example needs to observe a real outermost commit. Check any global Pest trait configuration before copying it.

## Assert both sides of the boundary

Append these tests to the same file:

```php
test('the job waits for a successful commit', function () {
    DB::transaction(function () {
        DB::table('commit_probes')->insert(['value' => 'ready']);
        CaptureCommitProbe::dispatch()->onConnection('sync')->afterCommit();

        expect(CaptureCommitProbe::$observed)->toBe([]);
    });

    expect(CaptureCommitProbe::$observed)->toBe([
        ['level' => 0, 'value' => 'ready'],
    ]);
});

test('rollback discards the job', function () {
    expect(function () {
        DB::transaction(function () {
            DB::table('commit_probes')->insert(['value' => 'ready']);
            CaptureCommitProbe::dispatch()->onConnection('sync')->afterCommit();

            throw new RuntimeException('Abort the operation');
        });
    })->toThrow(RuntimeException::class, 'Abort the operation');

    expect(CaptureCommitProbe::$observed)->toBe([]);
    expect(DB::table('commit_probes')->count())->toBe(0);
});

test('an inner commit does not release the job', function () {
    DB::transaction(function () {
        DB::transaction(function () {
            DB::table('commit_probes')->insert(['value' => 'ready']);
            CaptureCommitProbe::dispatch()->onConnection('sync')->afterCommit();
        });

        expect(CaptureCommitProbe::$observed)->toBe([]);
    });

    expect(CaptureCommitProbe::$observed)->toBe([
        ['level' => 0, 'value' => 'ready'],
    ]);
});
```

The first assertion inside the transaction is essential. Checking only the final array would also pass if the job ran too early and read its own connection's uncommitted data. Recording transaction level zero makes the intended boundary visible in the result.

The rollback test uses the documented [`DB::transaction()` exception behavior](https://laravel.com/php/docs/13.x/database#database-transactions): an exception rolls back the transaction and is rethrown. The nested test catches a different mistake: treating the end of an inner transaction as permission to start dependent work.

Run the file with `php artisan test tests/Feature/CommitBoundaryTest.php`. As a useful check on the tests themselves, remove `afterCommit()` temporarily: the commit and nested tests should detect early execution, and the rollback test should detect the unwanted job run.

These tests establish callback timing on one SQLite connection with the synchronous driver. They do not reproduce isolation between two database connections, Redis or SQS delivery, worker restarts, or replica lag. Add an integration test using the database and queue topology you actually deploy when those behaviors matter.

## Decide what must survive a process failure

Waiting for commit addresses ordering. There can still be a gap between committing database changes and successfully handing a message to an external queue. If the process exits in that interval, the database change can remain without its follow-up work.

For a workflow that must recover from that gap, consider a transactional outbox: write the business change and an outgoing message record in the same database transaction, then have a separate publisher deliver pending messages. AWS's [transactional outbox guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) explains this dual-write problem and the need for idempotent consumers when messages can be delivered more than once.

That adds operational work: pending-message monitoring, retries, cleanup, and duplicate handling. Choose it from the workflow's recovery requirements. A disposable preview rebuild and a required accounting notification deserve different failure policies.

When reviewing a dispatch, ask three concrete questions: does the job need committed data, what should happen if the transaction rolls back, and how will missing follow-up work be recovered? Put the first two answers into tests. Make the third an explicit design decision before calling the workflow reliable.
