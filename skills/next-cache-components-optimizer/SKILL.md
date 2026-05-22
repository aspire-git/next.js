---
name: next-cache-components-optimizer
description: >
  Optimize a Next.js app that has `cacheComponents: true` —
  either the static shell on first paint, or the in-app
  navigation between routes. Picks the matching diagnostic
  loop and runs it.
---

# next-cache-components-optimizer

Two loops, shared levers and primitives, different diagnostics:

- **Page-render loop** ([ppr-loop.md](./ppr-loop.md)) — grow the
  static shell of a single page. Rank Suspense fallback areas on
  a shell-only render.
- **Nav loop** ([instant-nav-loop.md](./instant-nav-loop.md)) —
  make navigating from A to B render a usable shell on the same
  frame as the click. Diff Suspense boundaries between A
  (`Cap1`) and B post-`pushstate` (`Cap2`).

Pick one and run it end-to-end.

## requires

- `next-dev-loop` initiated for this session.
- `cacheComponents: true` in `next.config.ts`. Refuse otherwise.

## preflight (shared)

1. Confirm `cacheComponents: true`. The user-driven browser
   from `next-dev-loop` must be open.
2. `agent-browser get url` to anchor the current route.

Don't set the instant cookie here; each loop sets it when needed.

## decide which loop

- **Page-render** when the complaint is about one route's
  initial load. Read [ppr-loop.md](./ppr-loop.md).
- **Nav** when it's about navigating between two routes. Read
  [instant-nav-loop.md](./instant-nav-loop.md).

Ambiguous → ask.

## broken-view signals (shared)

Both loops stop and surface the bailout from `mcp get_logs`
(`NEXT_STATIC_GEN_BAILOUT` / `blocking-route`) when:

- `mcp get_page_metadata` returns `segments: []` or
  `routerType: "pages"` on an app route.
- The page returns HTTP 500.
- A visibly-rendered page reports zero Suspense boundaries.

## two refactor levers (shared)

- **Push down** — extract I/O into a Suspense-wrapped child so
  the parent stays static and static siblings lift into the
  shell. Autonomous when trivial.
  - **Recurse, don't blind-wrap.** If a Suspense boundary
    already wraps a component containing both static content
    and the I/O, read inside, extract the I/O-dependent JSX
    into a new leaf, and lift the static siblings up.
- **Cache** — `'use cache'` + `cacheLife(<profile>)`. Always
  ask the user for freshness; map to a preset (`seconds` /
  `minutes` / `hours` / `days` / `weeks` / `max` / `default`).

Push-down and cache compose: push-down lifts static structure,
cache eliminates the remaining data gap.

## anti-patterns (shared)

- `<Suspense fallback={null}>` — passes Instant Insights but
  blanks the UI. Refuse.
- `unstable_instant = false` — escape hatch, not a fix.

## gotchas (shared)

- `cacheLife` presets: `packages/next/src/server/config-shared.ts`.
- Turbopack caches stale compile errors — touch the file to force
  recompile.
- Dev is slow — poll DOM stability (two consecutive identical
  reads at 200ms intervals).

## reference (shared primitives)

```
next-instant-navigation-testing       cookie freezes streaming;
                                      visible = shell + fallbacks

POST /__nextjs_original-stack-frames  compiled chunk → user
                                      file + line + column

cacheLife('<profile>')                default | seconds | minutes
                                      | hours | days | weeks | max
```

Per-loop primitives in [instant-nav-loop.md](./instant-nav-loop.md).

## teardown (shared)

Delete the cookie by name — overwrite with an expired stamp:

```
agent-browser cookies set next-instant-navigation-testing x \
  --url <origin> --expires 1
```

Never `agent-browser cookies clear` (no args) — wipes auth.

---

Sibling of `next-dev-loop` — initiate that first.
