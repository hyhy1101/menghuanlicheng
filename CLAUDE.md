# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

梦幻里程 ("Fantasy Mileage") is a single-machine, offline Electron desktop app for logging per-session game income and calculating net profit and efficiency. It has no login, no account, and no HTTP server. Runtime network access is disabled by design; the only network call is a manual "check update" against a hard-coded GitHub repo (`packages/shared/src/constants.ts`, `UPDATE_REPO`).

pnpm workspace. Requires Node >= 22 and pnpm 11.24 (`packageManager` field).

## Commands

```bash
pnpm install

# Normal development loop: Vite renderer (:5174) + Electron main process together
pnpm dev

# One layer only
pnpm --filter @lc/client run dev        # Vite only; opens in a browser without window.lc, so API calls fail
pnpm --filter @lc/desktop run dev       # Builds main/preload then launches Electron; expects Vite on :5174

pnpm -r typecheck                       # vue-tsc for client, tsc for desktop/core/shared
pnpm --filter @lc/client run typecheck  # Typecheck a single workspace
pnpm lint                               # ESLint, --max-warnings 0
pnpm format                             # Prettier write

pnpm build                              # client build (vue-tsc + vite) then main/preload esbuild
pnpm pack:win                           # Windows x64 NSIS installer -> apps/desktop/release/
node scripts/check-no-data.mjs --all    # Commit gate: reject data files (db/csv/sql/backups)
```

There is **no test runner configured** — no `test` script and no vitest/jest/playwright dependency. `pnpm -r typecheck` and `pnpm lint` are the available automated checks; verify behavior by running the app with `pnpm dev`.

The desktop dev script builds main/preload once and spawns Electron; it does **not** watch. After changing `packages/core`, `apps/desktop/electron/**`, or `apps/desktop/scripts/**`, restart `pnpm --filter @lc/desktop run dev` (or the whole `pnpm dev`). Only the Vue renderer gets Vite HMR.

For the first packaged build, electron-builder downloads NSIS; in mainland China set:

```bash
export ELECTRON_BUILDER_BINARIES_MIRROR=https://npmmirror.com/mirrors/electron-builder-binaries/
pnpm pack:win
```

## Architecture

### Process layers and the request path

```
Vue views / Pinia stores
  └─ apps/client/src/api/http.ts        (window.lc.call, unwraps { code, msg, data })
       └─ preload (contextBridge)        (narrow allowlist, no Node/fs/network)
            └─ ipcRenderer.invoke('api:call', method, path, body)
                 └─ apps/desktop/electron/main.ts
                      └─ @lc/core callApi() → Hono app.request()   (no port, no HTTP listener)
                           └─ core routes → drizzle-orm → @libsql/client → SQLite
```

- **Renderer** (`apps/client`) is Vue 3 + Pinia + Element Plus + Vue Router. It may import `@lc/shared` only — never `@lc/core`, which is Node-only.
- **Desktop** (`apps/desktop`) owns the database, files, tray, notifications, backups, update check, and image protocol. `preload.ts` is the only privileged surface, exposing domain methods on `window.lc`. `contextIsolation: true`, `nodeIntegration: false`.
- **Core** (`packages/core`) is a Hono app used purely as an in-process router. `callApi()` calls `app.request(path, init)` directly; nothing listens on a port. It is bundled into `apps/desktop/dist/main.cjs` by esbuild (only `electron` and `@libsql/*` stay external).
- **Shared** (`packages/shared`) holds DTO types, enums, and Zod request schemas used by both the routes and the client.

All responses use the envelope `{ code, msg, data }`. Routes return `ok(data)`; errors are thrown as `ApiError` (`packages/core/src/middleware/error.ts`) and converted to the envelope. `callApi` throws on non-200, IPC converts that to `{ ok: false, code, msg }`, and `api/http.ts` rethrows it as `ApiError` in the renderer.

### Startup sequence

`apps/desktop/electron/main.ts` on `app.whenReady()`:

1. `initLocalDb(paths, dbFile)` — opens SQLite, wires the module-level `db`, runs migrations, seeds built-in data if tables are empty.
2. Registers the `app-img` protocol.
3. Creates a daily backup (non-blocking).
4. Loads settings (cached for tray/close behavior), registers IPC handlers, creates window and tray.
5. Starts the activity reminder scheduler (`notify.ts` polls the next 2 days of occurrences every 30 s and fires system notifications plus an in-app banner).

Closing the window hides to tray rather than quitting (unless `closeToTray` is false), so reminders keep working. The app holds a single-instance lock.

### Database and domain invariants

- Schema: `packages/core/src/db/schema.ts`. Migrations are a hand-written **append-only** array in `db/migrate.ts`, applied by `PRAGMA user_version`. Never edit an already-shipped migration; append a new one and update `schema.ts` in lockstep.
- `seedIfEmpty()` imports categories, items, and activity/source rules only when the corresponding table is completely empty, so upgrades don't overwrite user edits.
- SQLite file: `%APPDATA%\梦幻里程\data.db` (`app.getPath('userData')`). WAL, `busy_timeout=5000`, foreign keys on. `@libsql/client` is used specifically to avoid `electron-rebuild`/native compilation.
- Time is stored as local wall-clock strings, `YYYY-MM-DD HH:mm:ss` or `YYYY-MM-DD`, with no timezone conversion (`lib/time.ts`). Amounts are integers in 两.
- Point-card cost: 6 points/hour × role count × server card price; the card price is **snapshotted into the record at session start**, so later price changes don't alter history (`lib/calc.ts`, `lib/price.ts`).
- Sessions (`mileage_record`) are `ACTIVE` → `FINISHED` or `DISCARDED`. One active session per team **or** per role; different teams can record concurrently. Ending a session computes totals and writes the card-cost row plus the daily stats inside one transaction (`routes/sessions.ts`).
- `income_daily_stats` is fully recomputed per affected date (`lib/stats.ts`), never incrementally summed — dashboard/analysis read from it.
- Price model: item × server has three tiers (merchant, personal, user). Only fixed-price items store prices; floating-price items record the deal price per detail row.
- Activity rules live in `game_source.rules` JSON and support `DAILY`, `WEEKLY`, `MONTHLY_NTH` (`lib/activity.ts`).

### Renderer structure

- Stores: `app` (settings/profile/app info), `record` (all concurrent sessions + `currentId`; `session` is a derived getter so views see only the selected one), `theme`.
- Router guard sends first-run users to `/onboarding` based on `settings.onboardingDone`.
- `api/http.ts` translates reactive bodies to plain JSON before IPC (`toPlainBody`). Vue `reactive`/`ref` are Proxies and cannot be structured-cloned; bypassing this wrapper produces "An object could not be cloned".
- Theming: four styles (`neumorphic`, `soft`, `glass`, `playful`) applied via `<html class="dark" data-style data-accent>`. Only `neumorphic` allows light/dark and accent selection; the others have a forced mode and fixed accent (`themes/index.ts`, `stores/theme.ts`). State is persisted in `localStorage` under `lc_theme`.

### Assets

- `app-img://local/<relative path>` is served by the main process (`electron/image.ts`). Paths starting with `user/` resolve under `userData/images` (user uploads, survive upgrades); everything else resolves under the bundled assets dir (dev: `apps/client/public`; packaged: `renderer/`). Built-in item icons are 147 PNGs in `apps/client/public/items`.
- Vite uses `base: './'` because packaged pages load over `file://`; absolute paths would blank the window.

### Packaging

- Renderer build output: `apps/client/dist`. Main/preload: `apps/desktop/dist/main.cjs` and `preload.cjs` (CJS, required for Electron preload).
- electron-builder copies `../client/dist` into the asar as `renderer`, unpacks `@libsql`, and overrides the packaged `name` to `menghuanlicheng` so the install directory stays ASCII (`scripts/pack.mjs`).
- Installer is non-one-click, keeps user data on uninstall.

## Common editing recipes

**Add or change an API endpoint**
1. Put DTO/request types and any Zod schema in `packages/shared` (`types.ts`, `schemas.ts`), exported through `index.ts`.
2. Add the route under `packages/core/src/routes/*` using `zValidator` and `db` from `db/current.ts`; mount a new router in `app.ts`.
3. Add a typed method in `apps/client/src/api/*` rather than calling `http` from a view.

**Change the database shape**
1. Append a new SQL entry to `MIGRATIONS` in `db/migrate.ts`.
2. Update the matching table in `db/schema.ts`.
3. Update `db/reset.ts` if initialization should clear the new table.
4. Update `seed.ts`/`db/seed/*` only if the change affects built-in data.

## Gotchas

- Never commit data artifacts. Real user data (`data.db`, exports, backups) must stay out of git; `scripts/check-no-data.mjs` is a manual gate (not wired to a hook or CI).
- The renderer must not import `@lc/core` (Node APIs would break the browser bundle) — use `@lc/shared` plus the `window.lc` bridge.
- Don't pass Vue proxies across IPC; always go through `api/http.ts`.
- Main-process logs use `console.error` for startup failures (backup, settings); there is no logging framework.
- UI strings and code comments are Chinese; identifiers remain English. Prettier: no semicolons, single quotes, width 100, no trailing comma, LF.
- Preserve the security boundaries: CSP in `apps/client/index.html`, the `openExternal` https+github.com allowlist, and the image-protocol path-traversal check.
