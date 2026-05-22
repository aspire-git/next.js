---
name: next-cache-components-optimizer
description: >
  Optimize a Next.js app that has `cacheComponents: true` —
  either the static shell on first paint, or the swap when
  navigating between routes. Picks the matching diagnostic loop
  and runs it.
---

# next-cache-components-optimizer

The agentic optimization loop for `cacheComponents` apps. Two
loops live here, sharing the same levers and primitives but
diagnosing different things:

- **Page-render loop** ([[ppr-loop]]) — grow the static shell of a
  single page so first paint is as filled-in as possible. Diagnose
  by ranking Suspense fallback areas on a shell-only render.
- **Nav loop** ([[instant-nav-loop]]) — make the swap from route
  A to route B commit a usable shell immediately. Diagnose by
  diffing Suspense boundaries between A (`Cap1`) and B post-`pushstate`
  (`Cap2`).

Pick exactly one loop per session and follow it end-to-end.

## requires

- `next-dev-loop` already initiated for this session.
- `cacheComponents: true` in `next.config.ts`. Without it there's
  no static shell to optimize — refuse.

## preflight (shared)

1. Confirm `cacheComponents: true` in `next.config.ts`. The
   user-driven browser session from `next-dev-loop`'s preflight
   must already be open.
2. Read `agent-browser get url` to anchor where the user is right
   now. If the loop you're about to run needs more state setup
   (a nav target, a specific path), the per-loop reference says so.

The instant cookie (`next-instant-navigation-testing`) is **not**
set in preflight. Each loop sets it at the step it needs it,
because for nav diagnosis it would corrupt `Cap1` if held too
early.

## decide which loop

Read the user's request and pick:

- **Page-render loop** — when the complaint is about _one route_
  feeling slow on initial load, or about wanting more of a page
  prerendered before any dynamic data streams in. Phrasing like
  "this page is slow", "the dashboard takes forever to load",
  "make the shell bigger". Now `Read` [[ppr-loop]] and follow it.
- **Nav loop** — when the complaint is about _moving between two
  routes_ feeling slow, or about a click that should feel instant
  but stutters. Phrasing like "clicking from X to Y is slow",
  "this nav feels janky", "the swap stalls". Now `Read`
  [[instant-nav-loop]] and follow it.

When the request is ambiguous (just "feels slow"), ask the user
which scenario they mean. Don't pick both.

## two refactor levers (shared)

Both loops use the same two levers, with the same autonomy rules:

- **Push down** — extract an I/O into a Suspense-wrapped child so
  the parent stays static, lifting any static siblings into the
  shell. Mechanical; apply autonomously when trivial.
  - **Recurse, don't blind-wrap.** If a Suspense boundary already
    wraps a component that contains _both_ static content and the
    I/O, do not push-down on that wrapper — that just re-wraps in
    Suspense. Read inside, find the actual `await`, extract the
    I/O-dependent JSX into a new leaf, and lift the static
    siblings up. The wrapper's `<Suspense>` may even become
    unnecessary at the parent level.
- **Cache** — wrap the I/O in `'use cache'` + a `cacheLife`
  profile. Freshness is a domain judgment; never invent a
  profile, always ask the user with the named presets
  (`seconds` / `minutes` / `hours` / `days` / `weeks` / `max` /
  `default`).

Push-down only shrinks the dynamic hole; cache eliminates it.
For maximum benefit you can apply both — push-down to lift the
static structure, then cache on the extracted leaf to make the
remaining data prefetchable.

## anti-patterns (shared)

- **Null-fallback shortcut.** `<Suspense fallback={null}>` or
  empty-string fallback satisfies the framework's structural
  check (Instant Insights) but produces a blank during the wait.
  Reject; the fallback should give the user something
  content-shaped to look at.
- **`unstable_instant = false`** on a layout (nav loop) or a
  static-bailout opt-out (page loop) is an escape hatch, not a
  fix. Compiles but defeats the goal. Don't recommend.

## gotchas (shared)

- `cacheLife` presets live in
  `packages/next/src/server/config-shared.ts`.
- Turbopack sometimes caches a stale compile error after the
  underlying issue is fixed. Touch the offending file to force
  recompile.
- Dev mode is slow. Always poll DOM stability (two consecutive
  identical reads at 200ms intervals) — never read at a fixed
  sub-second delay.

## reference (shared primitives)

```
next-instant-navigation-testing       cookie freezes streaming; what's
                                      visible = static shell + fallbacks

POST /__nextjs_original-stack-frames  compiled chunk URL + line/col
                                      → user file + line/col

cacheLife('<profile>')                default | seconds | minutes | hours
                                      | days | weeks | max
```

Per-loop primitives (`pushstate`, `unstable_instant`) live in
[[instant-nav-loop]].

## teardown (shared)

Remove the `next-instant-navigation-testing` cookie by name.
`agent-browser` has no delete-by-name subcommand — overwrite with
an expired timestamp:

```
agent-browser cookies set next-instant-navigation-testing x \
  --url <origin> --expires 1
```

(`--expires 1` is epoch second 1.) Do not use `agent-browser
cookies clear` (no args) — that wipes the user's auth.

---

Sibling of `next-dev-loop` — initiate that first. Then this
skill picks the loop matching the work.
