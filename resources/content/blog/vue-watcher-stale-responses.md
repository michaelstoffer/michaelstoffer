---
title: "Keep Stale Search Responses Out of Vue State"
excerpt: Cancel superseded fetches, protect loading and error state, and test response order with Vue watcher cleanup and controlled promises.
cover: /media/blog/vue-watcher-stale-responses/cover.webp
published_at: "2026-12-01 08:00:00 -0500"
modified_at: "2026-12-01 08:00:00 -0500"
status: published
tags: ["Vue", "JavaScript", "Testing", "Maintainability"]
---

A search field can show the wrong results even when every request succeeds. Type `vue`, then `vue watcher`. If the first request finishes last, a straightforward assignment can replace the newer results with the older ones.

The same race can affect the spinner and the error message. An obsolete request can finish its `finally` block while the current request is still running, or report a failure for a search the reader has already replaced.

The useful rule is small: once a watcher run is invalidated, its asynchronous work must stop writing to the state owned by that watcher.

This example uses Vue 3.5's `onWatcherCleanup`, checked against this site's installed Vue 3.5.44. It extends the fetching idea in [Getting Started with Vue 3 Composables](/blog/getting-started-with-vue-3-composables) to a changing search term. The endpoint below is an example contract, not an API provided by this site.

## Give each watcher run its own cancellation signal

Vue's [watcher cleanup documentation](https://vuejs.org/guide/essentials/watchers.html#side-effect-cleanup) explains when cleanup runs and the Vue 3.5 requirement. Register `onWatcherCleanup` before the first `await`; it needs the currently executing watcher context.

Save this as `useSearch.mjs`. In a Laravel frontend, it could live under `resources/js/composables/`.

```js
import { onWatcherCleanup, ref, watch } from 'vue';

export function useSearch(query, fetcher = globalThis.fetch) {
    const results = ref([]);
    const error = ref(null);
    const loading = ref(false);

    watch(query, async (value) => {
        const controller = new AbortController();

        onWatcherCleanup(() => controller.abort());

        const term = value.trim();
        results.value = [];
        error.value = null;
        loading.value = false;

        if (term === '') return;

        loading.value = true;

        try {
            const response = await fetcher(
                `/api/search?q=${encodeURIComponent(term)}`,
                { signal: controller.signal },
            );

            if (!response.ok) {
                throw new Error(`Search failed (${response.status}).`);
            }

            const payload = await response.json();

            if (!Array.isArray(payload.data)) {
                throw new Error('Unexpected search response.');
            }

            if (!controller.signal.aborted) {
                results.value = payload.data;
            }
        } catch (failure) {
            if (!controller.signal.aborted) {
                error.value = failure instanceof Error
                    ? failure.message
                    : 'Search failed.';
            }
        } finally {
            if (!controller.signal.aborted) {
                loading.value = false;
            }
        }
    });

    return { results, error, loading };
}
```

The example expects a string ref and a same-origin GET endpoint returning JSON shaped like `{ "data": [{ "id": 1, "title": "Example" }] }`. The array check catches a malformed outer response; a real application should validate the item fields it renders too. Authentication, authorization, and query limits belong in the endpoint.

Each callback gets a fresh controller. Cleanup aborts that run's signal before a replacement callback executes. The [Vue reactivity API](https://vuejs.org/api/reactivity-core.html#watch) also documents cleanup when a watcher stops. Create this composable synchronously inside component setup so Vue can associate its watcher with the component's lifetime.

There is deliberately no immediate request: the input starts empty, and `watch` runs when it changes. Clearing the field invalidates the previous run and resets the display without another fetch. This version also clears previous results when a new search starts. Keeping them visible is a valid alternative, but the interface should make clear which query produced them.

## Cancel the request and guard the writes

Passing the signal lets native `fetch` participate in cancellation. The [Fetch Standard's abort algorithm](https://fetch.spec.whatwg.org/#abort-fetch) covers rejecting the fetch promise and erroring readable request or response bodies. That matters when the response headers have arrived but `response.json()` has not finished.

The guards solve a separate local problem: deciding whether this callback still owns the UI state. They remain useful if an adapter ignores cancellation, or if later asynchronous processing does not accept a signal. The [DOM Standard](https://dom.spec.whatwg.org/#interface-abortsignal) defines the signal's aborted state; here that state doubles as the run's invalidation marker.

Guard all three writes after asynchronous work: results, errors, and loading. Suppressing only an `AbortError` would leave the success and `finally` paths able to modify current state when a dependency ignores the signal. Conversely, ignoring every failure would hide genuine network, HTTP, or JSON errors from the active request.

Cancellation does not promise that the server stopped its work. Use this pattern for read-only search requests; it is not a way to undo a submitted mutation.

Vue batches watcher callbacks by default. These guards protect a run after its cleanup has executed; they do not make every keystroke a synchronous invalidation boundary. For a normal search field, that batched behavior is appropriate. The tests below explicitly advance Vue's queue before settling requests.

## Test the response order without a slow network

Waiting for a random delay makes a race test unreliable. Instead, let the test choose which promise resolves first.

Save this beside the composable as `useSearch.test.mjs`, then run `node --test useSearch.test.mjs` in a project with Vue installed. It uses Node's built-in test runner and Vue's reactivity APIs, so no browser or additional test package is needed for this state-level check.

```js
import assert from 'node:assert/strict';
import test from 'node:test';
import { effectScope, nextTick, ref } from 'vue';
import { useSearch } from './useSearch.mjs';

test('an old result cannot replace the current result', async () => {
    const pending = [];
    const fetcher = (url, { signal }) => new Promise((resolve) => {
        pending.push({ url, signal, resolve });
    });
    const query = ref('');
    const scope = effectScope();
    const state = scope.run(() => useSearch(query, fetcher));
    const settle = () => new Promise((resolve) => setImmediate(resolve));
    const response = (title) => ({
        ok: true,
        json: async () => ({ data: [{ id: 1, title }] }),
    });

    try {
        query.value = 'vue';
        await nextTick();
        query.value = 'vue watcher';
        await nextTick();

        assert.equal(pending[0].signal.aborted, true);
        assert.equal(pending[1].url, '/api/search?q=vue%20watcher');

        pending[1].resolve(response('Current'));
        await settle();
        pending[0].resolve(response('Obsolete'));
        await settle();

        assert.equal(state.results.value[0].title, 'Current');
        assert.equal(state.error.value, null);
        assert.equal(state.loading.value, false);
    } finally {
        scope.stop();
    }
});
```

The fake fetcher intentionally ignores abort events. That makes the stale completion reach the code after `await`, proving the guard works as well as checking that cleanup aborts the signal. It does not test the browser's networking implementation.

Add companion cases for the other ownership boundaries:

- Finish the old request while the new one is pending. Loading must remain true.
- Reject an old request after replacement. Its error must stay hidden.
- Fail the active request with an HTTP error or malformed JSON. Show that error and clear loading.
- Clear the query while a request is pending. Abort it, leave empty results, and make no new request.
- Stop the effect scope while a request is pending. Its signal must be aborted, and a late completion must leave state unchanged.

A component test should separately check the input, loading announcement, errors, and rendered results. The state test establishes response ownership; it does not establish accessible UI behavior.

## Keep request ownership separate from request frequency

Debouncing can reduce how often searches start. It does not settle the question of which in-flight response may update the screen. Even two debounced requests can finish out of order.

For an Inertia page, keep this example scoped to a separate JSON search widget. If searching is an Inertia navigation that replaces page props, use the installed Inertia version's visit lifecycle and cancellation facilities instead of layering this fetch helper over the same page data.

The review question is concrete: can any obsolete success, failure, or cleanup path still write to the active search's state? Check all three, and test them in an order the network is free to produce.
