# instant-nav-loop (sub-reference of next-cache-components-optimizer)

The diagnostic loop for **in-app navigation** optimization: make
the swap from route A to route B commit a usable shell on the
same frame as the click.

A strictly smaller problem than page-render. Where the page-render
loop asks "can root → page render a static shell?", this loop
asks "can LCA(A, B) → B render a static shell?" — the LCA layout
stays mounted across the nav with its already-resolved data;
only segments new to B's path need a shell. A dynamic-root app
can still ship instant in-app nav.

The hard part is **the diff**: telling apart what changed on the
nav (`Cap2 − Cap1`, nav concerns) from what stayed (`Cap1 ∩ Cap2`,
PPR concerns the user opted out of). When `Cap2 − Cap1` has
multiple candidates, fix the one closest to LCA(A, B) first — a
blocker nearer the top of the changed subtree gates everything
beneath it.

This loop is **complementary to** Next.js's built-in Instant
Insights. Instant Insights validates that Suspense boundaries
exist around dynamic accesses (structural check). This loop
verifies that the resulting fallbacks are actually usable
(visual check) — closing the `<Suspense fallback={null}>`
loophole that satisfies the structural check but produces a
blank UI during the wait.

## preflight (in addition to the shared preflight)

The user-driven browser session must already be open at A. Read
`agent-browser get url` to anchor A. Then ask the user to perform
the nav to B in the headed browser — click the link / button /
interaction that real users would. This handles auth gates,
complex URLs, and click-only navs without anyone typing a URL.
Read `agent-browser get url` again to anchor B.

Do **not** set the instant cookie in preflight. It also affects
direct-load (not only client-side nav) — setting it now would
lock A's DOM into the pending state and corrupt `Cap1`. Set it
only for the verify step's direct-load.

## loop

### diagnose

1. **Validate the view on A.** Confirm A actually rendered —
   not the dev error overlay, not a 500. Signals A is broken;
   surface the bailout from `mcp get_logs` and stop:
   - `mcp get_page_metadata` returns `segments: []` or
     `routerType: "pages"` on what should be an app route.
   - The page request returns HTTP 500.
   - The suspense tree reports zero boundaries on a page that
     visibly rendered something.

2. **Capture A's boundaries.** Wait for DOM stability (two
   consecutive identical reads at 200ms intervals). Run
   `agent-browser react suspense --json` → record as `Cap1`.

3. **Navigate via `pushstate B`.** This calls
   `window.next.router.push()` under the hood — the real
   client-side nav code path including the segment-cache fetch.
   Wait for DOM stability again. Re-run the validation on B
   (URL is now B, page rendered, no 500). Record `Cap2`.

4. **Diff.** `Cap2 − Cap1` is the set of segments newly mounted
   on B's path — the nav-actionable candidates. `Cap1 ∩ Cap2` is
   the shared ancestors (LCA-and-above); those are PPR concerns
   the user opted out of, not nav blockers.

5. **Resolve each candidate to user source** via
   `POST /__nextjs_original-stack-frames`. Blocker classification
   (the `blocker` field) is a soft hint — `fetch()` often
   classifies as `unknown` — rely on the resolved JSX site and
   the source you read.

6. **If one boundary dominates `Cap2 − Cap1`,** push-down on it
   only nests Suspense — that wrapper _is_ the new segment's
   shell. Read the source it wraps, enumerate the awaits and
   async children inside, and treat _those_ as the real
   candidates. Recurse with the inner set.

7. **Fallback for unwrapped async.** `react suspense` only sees
   _explicit_ `<Suspense>` boundaries. If the diff is empty but
   the nav still feels slow, direct-load B with the cookie set.
   A 500 `blocking-route` error in `mcp get_logs` names the
   unwrapped I/O. Filter the file:line to sources **below**
   LCA(A, B) — above-LCA bailouts are PPR concerns.

### decide

For each candidate, pick a lever (rules in the shared SKILL.md).
Nav-specific:

- **Push down** when the I/O sits in a layout/page/segment with
  extractable static siblings.
- **Cache** when no extractable structure remains.
- If the body is `await connection()` or any per-request work
  that cannot be cached or runtime-evaluated, the boundary is
  **genuinely unfixable** for instant nav. Surface the source
  location; do not propose a refactor.

### apply

Trivial push-down: extract the awaited call into an `async`
child; replace the parent with a sync function rendering the
static shell plus `<Suspense fallback={…}>` around the new
child. Pass values the child needs as props. The "parent" here
may be a layout — same recipe.

Cache: insert `'use cache'` at the top of the function body,
then `cacheLife('<profile>')` from the agreed preset.

### verify

Two checks, then a validation re-check:

1. **Two-capture diff still healthy (no cookie).** Navigate back
   to A, wait for stability, re-capture `Cap1`. `pushstate B`,
   wait for stability, re-capture `Cap2`. The targeted candidate
   should be gone from the diff or its fallback should now be
   content-shaped. If neither, undo.
2. **Direct-load with the cookie shows the prefetch surface.**
   Set the instant cookie now —
   `agent-browser cookies set next-instant-navigation-testing '[0,"p<random>"]' --url <origin>` —
   then `agent-browser open <B>` and read the body. What renders
   is what production would have prefetched: the static shell
   of B plus content-shaped fallbacks. A blank page means the
   shell isn't actually static; a `blocking-route` error in
   `mcp get_logs` names an unwrapped blocker.
3. **Re-run the diagnose validation on A and B.** A botched
   extract can introduce a no-shell state or a 500 — a forgotten
   prop, a moved import, an accidentally-imported server-only
   module. If validation fails on either route, undo.

## reference (loop-specific primitives)

```
agent-browser pushstate <url>     real client-side nav via
                                  window.next.router.push();
                                  zero HTTP request

unstable_instant = false          layout-level opt-out from the
                                  instant-shell requirement;
                                  escape hatch, anti-pattern
                                  when used to silence the
                                  framework rather than fix the
                                  blocker
```
