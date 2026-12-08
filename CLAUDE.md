# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

## Project

Arcade Vault — an online platform for playing games and competing for the highest score. The project is in its initial state (Create Next App scaffold); the README states that development follows **Spec Driven Design** using the `/spec` and `/spec-impl` skills from `Klerith/fernando-skills` (`npx skills@latest add Klerith/fernando-skills`). Write specs before implementing features.

## Commands

- `npm run dev` — dev server (Turbopack) at http://localhost:3000
- `npm run build` — production build (also type-checks)
- `npm run start` — serve the production build
- `npm run lint` — ESLint (flat config, `eslint-config-next` core-web-vitals + typescript)

No test runner is configured yet.

## Stack and architecture

- **Next.js 16.5 (App Router)** with React 19.3 and TypeScript strict. This Next version differs from training data: consult `node_modules/next/dist/docs/` (`app/`, `architecture/`, `index.md`, `llms.txt`) before writing Next-specific code.
- `next.config.ts` enables options that change rendering semantics:
  - `cacheComponents: true` — Cache Components model (`"use cache"`, dynamic data must be wrapped in `<Suspense>`); read the docs before fetching data in pages/layouts.
  - `partialPrefetching: true`
  - `experimental.agentFeedback: true` — causes `next dev` to rewrite `AGENTS.md`; commit that file rather than reverting it.
- **Tailwind CSS v4** is loaded through the `@tailwindcss/turbopack` loader configured in `next.config.ts` (`turbopack.rules` for `*.css`), not PostCSS — there is no `postcss.config` or `tailwind.config`. Theme tokens are defined with `@theme inline` in `app/globals.css`.
- Route props use Next's globally generated types (e.g. `LayoutProps<"/">`, `PageProps<...>`), produced in `.next/types` / `.next/dev/types` — run `dev` or `build` if they are missing.
- Path alias `@/*` maps to the repo root.
