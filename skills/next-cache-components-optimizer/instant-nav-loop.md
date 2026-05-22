# instant-nav-loop (sub-reference of next-cache-components-optimizer)

In-app navigation optimization: make navigating from route A to
route B render a usable shell on the same frame as the click.

Strictly smaller than page-render — only segments newly mounted
on B's path need a shell. The LCA layout stays mounted with its
already-resolved data, so a dynamic-root app can still ship
instant in-app navigation.

The hard part is **the diff**. `Cap2 − Cap1` = nav concerns;
`Cap1 ∩ Cap2` = above-LCA / PPR concerns out of scope. With
multiple candidates, fix the one closest to LCA(A, B) first.

Complementary to Next.js's Instant Insights, which checks
Suspense _existence_ (structural). This loop checks fallback
_quality_ (visual) — closing the `<Suspense fallback={null}>`
loophole.

## preflight (in addition to shared)

Browser already at A. Read `agent-browser get url` to anchor A.
Ask the user to perform the navigation to B in the headed
browser. Read `get url` again to anchor B.

Don't set the instant cookie yet — it locks the direct-load
state.

## loop

### diagnose

1. **Validate A** per the broken-view signals in SKILL.md.

2. **Capture A.** DOM stability (two consecutive identical reads
   at 200ms). `agent-browser react suspense --json` → `Cap1`.

3. **Navigate via `pushstate <B>`.** Real client navigation via
   `window.next.router.push()`. Wait for stability. Re-validate
   B. → `Cap2`.

4. **Diff.** `Cap2 − Cap1` = candidates. `Cap1 ∩ Cap2` =
   above-LCA, ignore.

5. **Resolve candidates** via `POST /__nextjs_original-stack-frames`.

6. **One boundary dominates →** recurse inside it.

7. **Empty diff but slow →** unwrapped async. Direct-load B with
   the cookie set; `mcp get_logs` surfaces a `blocking-route`
   500 naming the unwrapped I/O. Filter to sources below
   LCA(A, B); above-LCA bailouts are PPR concerns.

### decide / apply

Shared lever rules. Push-down recipes apply at layouts too.
`await connection()` and other per-request work are unfixable
for instant nav — surface the source, don't refactor.

### verify

1. No-cookie diff: target candidate gone or fallback
   content-shaped.
2. Cookie direct-load on B: static shell + content-shaped
   fallbacks. Blank or `blocking-route` 500 = not actually
   static.
3. Re-validate A and B.

## reference (loop-specific)

```
agent-browser pushstate <url>     real client navigation via
                                  window.next.router.push();
                                  zero HTTP request

unstable_instant = false          layout-level opt-out;
                                  escape hatch, anti-pattern
```
