# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

RepoGrep ("Repogrep — Ultra fast codebase search") is a small Next.js App Router app (Next 16, React 18, Tailwind 3) that searches GitHub repositories. It was scaffolded by Same/create-next-app and deploys to Netlify (`@netlify/plugin-nextjs`; `netlify.toml` build runs `npm install && npm run build`).

## Commands

Package manager is **bun** (`bun.lock`); don't mix in other managers locally.

- `bun dev` — dev server (`next dev -H 0.0.0.0 --turbopack`, port 3000)
- `bun run build` / `bun start` — production build / serve
- `bun run lint` — `tsc --noEmit && eslint . && biome lint src`; all three pass
- `bun run format` — `bunx biome format --write`

There is no test runner, and `next build` does not lint.

## Architecture

Two routes, no backend, no API routes:

- `src/app/page.tsx` — landing page. Client component with the search box and a hardcoded list of featured repos (static star counts). Submitting, or clicking a featured repo, navigates to `/search?q=<encoded query>` (featured repos pass `owner/name`).
- `src/app/search/page.tsx` — results page. Reads `q` via `useSearchParams` (wrapped in `Suspense`) and fetches **directly from the browser** against `https://api.github.com/search/repositories` (`sort=stars&order=desc&per_page=30`), unauthenticated, so it is subject to GitHub's anonymous rate limit. Icons and helpers (`formatStars`, `GitHubIcon`, `StarIcon`) are defined inline in the page files rather than shared components.
- `src/lib/utils.ts` — `cn()` (clsx + tailwind-merge). Path alias `@/*` → `src/*`. Nothing imports it yet, and there is no `src/components/`: `lucide-react` and `class-variance-authority` are unused scaffold leftovers, not signs of a shadcn component library. `tailwindcss-animate` is loaded as a plugin in `tailwind.config.ts`, so keep it.

There is no `next.config.*`; Next runs on defaults.

## Styling

Both pages are styled with hardcoded Tailwind arbitrary hex values (`bg-[#141414]`, `text-[#4aa39d]`, `border-[#2a2722]`, …); match these rather than introducing theme tokens. `globals.css` loads Inter and JetBrains Mono through a Google Fonts `@import` (not `next/font`) and defines a `.mono` class for the monospace face.

`tailwind.config.ts` carries shadcn-style colors (`background`, `card`, `border`, `accent`, …) defined as `hsl(var(--x))`, but `globals.css` sets those variables to hex values or not at all. Utilities such as `bg-background` or `border-border` therefore resolve to invalid colors — don't use them without first fixing the variables.

## Gotchas

- `tsconfig.json` sets `jsxImportSource` to `same-runtime/dist` (the `same-runtime` dependency from the Same scaffolding). Keep it unless deliberately removing both together.
- Owner avatars on the results page are plain `<img>` tags pointing at GitHub, so they need no image config. Nothing uses `next/image`; `netlify.toml` `[images] remote_images` allows only Unsplash and `same-assets.com`. The favicon in `layout.tsx` also points at `ext.same-assets.com`.
- Netlify builds with npm (`npm install && npm run build`) while the only lockfile is `bun.lock`, so deploys resolve dependencies from the `package.json` ranges, not the locked versions.
- `README.md` is the unmodified create-next-app boilerplate (it mentions Geist and Vercel, neither of which applies); don't treat it as documentation.
- Lint config is split: ESLint (`eslint.config.mjs`, flat config importing `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript` directly — don't reintroduce `FlatCompat`, it crashes ESLint 9 here) and Biome (`biome.json`, double quotes, space indent, scoped to `src/**/*.{ts,tsx}`), which does formatting and has its own linter enabled. Several a11y rules are intentionally off in both.
