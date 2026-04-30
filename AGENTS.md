# AGENTS.md

## Cursor Cloud specific instructions

This is a **pnpm workspace monorepo** for [vuepress-theme-reco v2.x](https://github.com/vuepress-reco/vuepress-theme-reco), a VuePress 2 blog/docs theme built with TailwindCSS. No backend services, databases, or Docker are needed.

### Project structure

- `packages/` — all publishable packages (theme core, plugins, shared utils, tailwindcss-config)
- `docs/` — documentation/demo site built with the theme itself (workspace member)
- `example/` — listed in workspace but currently empty

### Key commands

All commands are defined in the root `package.json`:

| Task | Command | Notes |
|------|---------|-------|
| Install deps | `pnpm install` | |
| Build TS | `pnpm build:tsc` | Compiles all packages' TypeScript (`pnpm -r build`) |
| Copy assets | `pnpm build:copy` | Copies `.vue`, `.css`, `.svg` etc. into `lib/` dirs |
| Dev server | `pnpm dev` | Starts VuePress dev server on **port 8087** |
| Lint | `pnpm lint` | ESLint for `.js`, `.ts`, `.vue` |
| Clean | `pnpm clean` | Removes build artifacts and VuePress cache |

### Important caveats

- **You must build before running `pnpm dev`**: The docs site imports from the workspace packages' `lib/` directories. Run `pnpm build:tsc && pnpm build:copy` before starting the dev server, otherwise you get missing module errors.
- **ESLint config is broken** (pre-existing): `pnpm lint` fails with `Unexpected top-level property "vuepress"` due to `eslint-config-vuepress@5.x` incompatibility with ESLint 8. This is a known upstream issue, not caused by local changes.
- **Hot reload scope**: The dev server (`pnpm dev`) hot-reloads changes to `docs/` content (markdown, config). Changes to package source files under `packages/*/src/` require rebuilding (`pnpm build:tsc && pnpm build:copy`) and restarting the dev server.
- **Node.js requirement**: `>=18.19.0` (see `packages/vuepress-theme-reco/package.json` engines field).
- **pnpm requirement**: `>=7`. The lockfile was generated with pnpm 9+; using pnpm 8 regenerates it (harmless but verbose warnings).
