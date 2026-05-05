# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> `CLAUDE.md` is a symlink to `AGENTS.md`. Edit `AGENTS.md` — both files stay in sync.

# Project

`astro-slidev` — Vite plugin that lets Slidev slides use `.astro` components by rendering them through Astro's experimental Container API at module-load time, then exposing the result as a Vue component.

# Repo layout

pnpm workspace monorepo:

- `packages/astro-slidev/` — the published package
  - `src/index.ts` — the Vite plugin (`resolveId` / `load` / `handleHotUpdate`, virtual CSS modules, dep-graph indexes)
  - `src/renderer.ts` — compiles an entry `.astro` and its transitive `.astro` deps to JS in a per-render session dir, then drives Astro's Container API
- `playground/` — Slidev project that consumes the local package via `workspace:*`. This is the manual rendering smoke test.
- `README.md` is a symlink to `packages/astro-slidev/README.md` — edit the real file.

There is currently no automated test suite — verify rendering changes by running the playground.

# Commands

This repo uses **`vite-plus` (`vp`)**, not raw `vite`/`tsc`/`vitest`. Always go through `vp`:

- `pnpm ready` (= `vp check && vp run --filter './packages/*' build`) — full check + build, run before declaring work done
- `vp run --filter astro-slidev build` — build the package (`vp pack`)
- `vp run --filter astro-slidev dev` — watch-mode build (`vp pack --watch`)
- `vp run --filter astro-slidev check` — typecheck + lint (`vp check`)
- `pnpm --filter playground dev` — run the Slidev playground to manually verify rendering

`vpx knip` runs separately in CI; `vp check` does not call it.

# Dependencies

- Install packages with `vp install` (do not invoke `pnpm install` / `pnpm add` directly).
- The pnpm catalog is the source of truth for versions — bump in `pnpm-workspace.yaml` under `catalog:`, then reference as `"catalog:"` in `package.json`. Don't pin versions directly in package files.
- `catalogMode: prefer` is set; new deps should use the catalog.
- TypeScript is `@typescript/native-preview` (the Go-based `tsc`). Do not switch to stock `typescript` for typechecks — `vp check` wires this up.
- Node `>=22.12.0`, pnpm 10.x.

# Code style

- ES modules only (`"type": "module"`). Use `import`/`export`, never `require`.
- Use `.ts` extensions in relative imports (`allowImportingTsExtensions` is on).
- File and directory names under `packages/*/{src,tests}` **must be kebab-case** (`.ls-lint.yml` enforces this).
- Public API of `astro-slidev` is whatever `src/index.ts` exports — keep it minimal. Only `./dist/index.mjs` is shipped via `exports`.

# Architecture

How a slide ends up rendering an `.astro` file end-to-end:

1. Slidev's Vite config opts `astro` into the component-extension list and registers `astroSlidev()` as a Vite plugin. From Slidev's side, an `.astro` import is just another component module.
2. The plugin (`src/index.ts`) intercepts `*.astro` IDs in `resolveId` / `load`. On load it delegates to `renderAstroFile` (`src/renderer.ts`), which for the entry and every transitively imported `.astro`:
   - Compiles via `@astrojs/compiler`, capturing per-file CSS chunks.
   - Runs the emitted JS through Vite's oxc transform to strip TS syntax (the Astro compiler preserves frontmatter verbatim, so `interface` / type annotations would otherwise reach Node's ESM loader as-is).
   - Writes each module into a fresh per-render session dir at `<root>/node_modules/.astro-slidev/s-<ts>-<n>/`, rewriting `.astro → .astro` imports to sibling `.mjs` files (filename = first 16 hex chars of `sha1(absPath)`). The fresh dir per render is what bypasses Node's ESM cache across HMR reloads.
   - `import()`s the entry, hands `mod.default` to `experimental_AstroContainer.renderToString`, then deletes the session dir.
3. The plugin emits a tiny Vue component whose `render()` returns a `<div class="astro-slidev">` with the rendered HTML set via `innerHTML`.
4. CSS is surfaced through virtual modules (`\0astro-slidev-css:<entryAbsPath>:<idx>.css`). The generated Vue module side-effect-imports each one so chunks flow through Vite's normal CSS pipeline (HMR included). Ordering is deterministic — entry first, then deps sorted — so virtual IDs stay stable across renders.
5. HMR: the plugin maintains `depsByEntry` / `entriesByDep` indexes and calls `addWatchFile` for every dep. When any `.astro` file changes, `handleHotUpdate` re-renders every entry that transitively depends on it, invalidates the entry module plus its virtual CSS modules, and stashes the freshly computed render in `preparedLoadByEntry` so the next `load` returns the same result without recomputing.
6. Renders are serialized per entry via `renderQueues` so concurrent loads/HMR events for the same file don't race. Cycles in `.astro → .astro` import graphs are safe because the import-path → filename map is computed before recursion.

# Known limitations (don't "fix" these without discussion)

These are documented constraints of the Container API approach, not bugs:

- No client hydration of `client:*` islands.
- No framework renderer integrations (React/Vue/Svelte/Solid/Preact inside `.astro`).
- No prop pass-through from the Vue host to the `.astro` module — it renders once with `{}` props.
- Astro Container API is upstream-experimental and may break on minor/patch bumps.

If a task touches one of these, surface it before changing behavior.

# Workflow

- Changesets: user-facing changes to `packages/astro-slidev` need a `.changeset/*.md` entry (`pnpm changeset`).
- `knip` runs in CI via `vpx knip` (not by `vp check`); if you add an entry point or intentionally-unused dep, update `knip.json` rather than silencing it elsewhere.
- After non-trivial changes run `pnpm ready`, and for rendering changes also `pnpm --filter playground dev` to eyeball a slide.
