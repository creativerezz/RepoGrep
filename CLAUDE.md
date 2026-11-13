# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

RepoGrep ("Repogrep — Ultra fast codebase search") is a small Next.js App Router app (Next 16, React 18, Tailwind 3) that searches GitHub repositories. It was scaffolded by Same/create-next-app and deploys to Netlify (`@netlify/plugin-nextjs`; `netlify.toml` build runs `npm install && npm run build`).

## Commands

Package manager is **bun** (`bun.lock`); don't mix in other managers locally.

- `bun dev` — dev server (`next dev -H 0.0.0.0 --turbopack`, port 3000)
- `bun run build` / `bun start` — production build / serve
- `bun run lint` — `bunx tsc --noEmit && next lint` (type check, then ESLint)
- `bun run format` — `bunx biome format --write`

There is no test runner.

## Architecture

Two routes, no backend, no API routes:

- `src/app/page.tsx` — landing page. Client component with the search box and a hardcoded list of featured repos (static star counts). Submitting, or clicking a featured repo, navigates to `/search?q=<encoded query>` (featured repos pass `owner/name`).
- `src/app/search/page.tsx` — results page. Reads `q` via `useSearchParams` (wrapped in `Suspense`) and fetches **directly from the browser** against `https://api.github.com/search/repositories` (`sort=stars&order=desc&per_page=30`), unauthenticated, so it is subject to GitHub's anonymous rate limit. Icons and helpers (`formatStars`, `GitHubIcon`, `StarIcon`) are defined inline in the page files rather than shared components.
- `src/lib/utils.ts` — `cn()` (clsx + tailwind-merge). Path alias `@/*` → `src/*`.

## Gotchas

- `tsconfig.json` sets `jsxImportSource` to `same-runtime/dist` (the `same-runtime` dependency from the Same scaffolding). Keep it unless deliberately removing both together.
- Remote images must be allowed in `netlify.toml` `[images] remote_images` (currently Unsplash and `same-assets.com`); the favicon in `layout.tsx` also points at `ext.same-assets.com`.
- Lint config is split: ESLint (`eslint.config.mjs`, next/core-web-vitals) is what `bun run lint` runs; Biome (`biome.json`, double quotes, space indent, scoped to `src/**/*.{ts,tsx}`) is used for formatting. Several a11y rules are intentionally off in both.
- `tsconfig.tsbuildinfo` is committed.
