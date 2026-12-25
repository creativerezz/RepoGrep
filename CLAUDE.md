# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

RepoGrep ("Repogrep — Ultra fast codebase search") is a small Next.js App Router app (Next 16, React 18, Tailwind 3) that searches GitHub repositories. It was scaffolded by Same/create-next-app and deploys to Netlify (`@netlify/plugin-nextjs`; `netlify.toml` build runs `npm install && npm run build`).

## Commands

Package manager is **bun** (`bun.lock`); don't mix in other managers locally.

- `bun dev` — dev server (`next dev -H 0.0.0.0 --turbopack`, port 3000)
- `bun run build` / `bun start` — production build / serve
- `bun run lint` — `bunx tsc --noEmit && eslint .` (type check, then ESLint). `next lint` no longer exists in Next 16, so ESLint is invoked directly.
- `bunx biome lint src` — Biome's linter, a separate check not wired into `bun run lint`. It currently reports one existing error (`noArrayIndexKey` in `src/app/page.tsx`).
- `bun run format` — `bunx biome format --write`

There is no test runner; verify changes with `bun run lint` and `bun run build` (both routes prerender as static).

Installing and building can rewrite tracked files (`bun.lock`, `next-env.d.ts`); don't commit that churn unless dependencies actually changed.

## Architecture

Two routes, no backend, no API routes:

- `src/app/page.tsx` — landing page. Client component with the search box and a hardcoded list of featured repos (static star counts). Submitting, or clicking a featured repo, navigates to `/search?q=<encoded query>` (featured repos pass `owner/name`).
- `src/app/search/page.tsx` — results page. Reads `q` via `useSearchParams` (wrapped in `Suspense`) and fetches **directly from the browser** against `https://api.github.com/search/repositories` (`sort=stars&order=desc&per_page=30`), unauthenticated, so it is subject to GitHub's anonymous rate limit. Icons and helpers (`formatStars`, `GitHubIcon`, `StarIcon`) are defined inline in the page files rather than shared components.
- `src/lib/utils.ts` — `cn()` (clsx + tailwind-merge). Path alias `@/*` → `src/*`. Currently unused, as are `lucide-react` and `class-variance-authority`; icons are hand-written inline SVGs.

### Styling

Pages are styled with Tailwind arbitrary hex values (`bg-[#141414]`, `text-[#d4a853]`, …), not theme tokens. The shadcn-style semantic colors in `tailwind.config.ts` (`bg-background`, `text-muted`, …) expand to `hsl(var(--x))`, but `globals.css` defines those variables as hex, so those classes produce invalid colors — match the existing hex palette instead. Fonts (Inter, JetBrains Mono) come from a Google Fonts `@import` in `globals.css`, not `next/font`; use the `.mono` class for monospace.

## Gotchas

- `tsconfig.json` sets `jsxImportSource` to `same-runtime/dist` (the `same-runtime` dependency from the Same scaffolding). Keep it unless deliberately removing both together.
- Remote images must be allowed in `netlify.toml` `[images] remote_images` (currently Unsplash and `same-assets.com`); the favicon in `layout.tsx` also points at `ext.same-assets.com`.
- Netlify builds with npm (no `package-lock.json`), so production resolves dependencies from the `package.json` ranges, not `bun.lock`.
- Lint config is split: ESLint (`eslint.config.mjs`, importing the flat configs `eslint-config-next/core-web-vitals` and `/typescript` directly — don't wrap them in `FlatCompat`, which crashes) is what `bun run lint` runs; Biome (`biome.json`, double quotes, space indent, scoped to `src/**/*.{ts,tsx}`) is used for formatting. Several a11y rules are intentionally off in both.
