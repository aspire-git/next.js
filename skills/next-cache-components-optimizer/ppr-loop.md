# ppr-loop (sub-reference of next-cache-components-optimizer)

Page-render optimization: grow the static shell of a single
`cacheComponents` page.

Rank candidates by visible pixel area; largest gap first.

## preflight (in addition to shared)

Set the instant cookie:

```
agent-browser cookies set next-instant-navigation-testing '[0,"p<random>"]' \
  --url <origin>
```

Reload. Visible content = static shell + Suspense fallbacks.

## loop

### diagnose

1. **Validate the view** per the broken-view signals in
   SKILL.md.

2. **List candidates.** `agent-browser react suspense`. Resolve
   compiled-chunk paths via `POST /__nextjs_original-stack-frames`.
   Trust the resolved JSX site over the `blocker` field —
   `fetch()` often classifies as `unknown`.

3. **Rank by rendered area.** Per candidate, take max(fallback
   rect on shell-only, rendered subtree rect on full). Fallback
   rect alone misleads when developers used an undersized spinner.

4. **One boundary dominates →** that wrapper is the shell. Read
   inside, enumerate the awaits, recurse with those.

### decide / apply

Use the shared lever rules. Recipes in SKILL.md.

### verify

Re-take shell-only — the targeted gap must shrink or vanish.
Re-validate the view; a botched extract can break the shell.
