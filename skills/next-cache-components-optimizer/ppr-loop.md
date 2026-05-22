# ppr-loop (sub-reference of next-cache-components-optimizer)

The diagnostic loop for **page-render** optimization: grow the
static shell of a single `cacheComponents` page so first paint
is as filled-in as possible.

The hard part is **prioritization**: rank candidates by visible
pixel area. Largest gap first.

## preflight (in addition to the shared preflight)

The user-driven browser session must already be open at the
target URL. Set the instant cookie now:

```
agent-browser cookies set next-instant-navigation-testing '[0,"p<random>"]' \
  --url <origin>
```

Value format `[0,"p<random>"]`. Reload. While the cookie is held,
dynamic streaming pauses and what's visible equals the static
shell + Suspense fallbacks.

## loop

### diagnose

1. **Validate the view.** Confirm the visible content is the
   shell, not the dev error overlay (which can paint a sparse
   viewport that mimics a partially-suspended shell). Any of these
   signals means it's a no-shell state — surface the bailout from
   `mcp get_logs` (look for `NEXT_STATIC_GEN_BAILOUT` /
   `blocking-route`) and stop:
   - `mcp get_page_metadata` returns `segments: []` or
     `routerType: "pages"` on what should be an app route.
   - The page request returns HTTP 500.
   - The suspense tree reports zero boundaries on a page that
     visibly rendered something.

2. **List candidates.** `agent-browser react suspense` lists every
   Suspense boundary on the current page and points at the JSX
   site. Source paths are compiled chunks; resolve them via
   `POST /__nextjs_original-stack-frames` to user file + line +
   column. Blocker classification (the `blocker` field) is a soft
   hint — `fetch()` often classifies as `unknown` — rely on the
   resolved JSX site and the source you read.

3. **Rank by rendered area.** Take both renders: shell-only
   (instant cookie set) and full (instant cookie removed by
   name — see the shared teardown). For each candidate, use the
   larger of its fallback rect (shell-only) and rendered subtree
   rect (full) as the per-candidate ROI. Sort descending. The
   fallback rect alone misleads when developers used an
   undersized spinner.

4. **If one boundary dominates, re-diagnose deeper.** When a
   candidate's rect covers roughly the entire viewport AND it's
   the only dynamic boundary, push-down is not the move — that
   wrapper _is_ the shell. Resolve the boundary's JSX site, read
   the source it wraps, recurse into the wrapped component, and
   enumerate each `await` and each async child. _Those_ are the
   real candidates; loop back to step 3 with them.

### decide

For each candidate, pick a lever (rules in the shared
SKILL.md's "two refactor levers" section). The page-render
specifics:

- **Push down** is the default when the I/O sits in a component
  with extractable static siblings.
- **Cache** when no extractable structure remains around the I/O,
  or when caching is the right semantic answer.

### apply

Trivial push-down: extract the awaited call into an `async`
child; replace the parent with a sync function rendering the
static shell plus `<Suspense fallback={…}>` around the new
child; pass values the child needs as props.

Cache: insert `'use cache'` at the top of the function body,
then `cacheLife('<profile>')` from the agreed preset.

### verify

Re-take the shell-only render. The targeted candidate's gap
should be strictly smaller, or gone (content promoted to shell).
If neither, undo — a refactor that compiles but doesn't grow the
shell is still a regression. Then re-run the diagnose-step-1
validation — a botched extract can introduce a no-shell state
where there wasn't one before.
