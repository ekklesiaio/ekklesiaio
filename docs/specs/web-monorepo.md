# Web monorepo (cross-repo spec)

Turns `web/` into a pnpm workspace (`apps/members`, `packages/ui`) **with no change a user can
see**. It is the first of the Guests product specs (`guests-product.md`): the guests front-end
(`guests-zone.md`) needs the shared shell in a package before it can exist. Doing the move on its own
means any breakage comes from the move, and "looks and works exactly as before" is the whole test.

**Status:** drafted (Dec 12, 2026).

- **Depends on:** nothing new. Overview: `guests-product.md`.
- **Repo handoffs (written per repo during `/build-spec`):**
  - `web/docs/design/WEB-MONOREPO.md`
  - `infra`: `compose.yaml` and the deploy runbook in `DEPLOYMENT-ROADMAP.md` (no handoff file)
- **Branch name in every repo:** `feature/web-monorepo`.
- **Permissions:** none.
- **Design:** none. Nothing visible changes; screenshots before and after must match.

## Implementation order

1. **`web`**: two stages, one commit each.
   1. `git mv` everything into `apps/members`, add the workspace root, fix the Dockerfile, CI and
      docs paths. Build, tests, lint and `pnpm smoke` pass on the new image.
   2. Move the shell and shared code into `packages/ui` (`@ekklesiaio/ui`). Nothing else changes.
2. **`infra`** (after step 1.1 is reviewed, since it needs the new Dockerfile path): compose build
   context, and the build commands in the deploy runbook.

## Rules (decided, don't reopen)

### Layout

1. **Repo layout:**
   ```
   web/
     apps/members/        today's app, moved with git mv (history: git log --follow)
     packages/ui/         @ekklesiaio/ui: shell and code both apps will share
     pnpm-workspace.yaml  packages: ['apps/*', 'packages/*'], plus today's allowBuilds
     package.json         private root: workspace scripts only, no app dependencies
     pnpm-lock.yaml       one lockfile
     .github/ docs/ .claude/ .githooks/ CLAUDE.md AGENTS.md GEMINI.md README.md LICENSE  (stay at the root)
   ```
   `docs/` stays at the repo root: handoffs keep their paths (`web/docs/design/<FEATURE>.md`).
2. **No published package.** Apps depend on `"@ekklesiaio/ui": "workspace:*"`. The package isn't
   built on its own: apps compile its TypeScript source through `transpilePackages`.
3. **One version of each dependency** for the whole repo (one lockfile). Next.js, React, HeroUI,
   next-intl and Tailwind are upgraded for every app at once.
4. **The `dev` port stays 3001** for `apps/members`. Root scripts run the members app by default
   (`pnpm dev`, `pnpm build`, `pnpm test`, `pnpm smoke` behave as today) and `pnpm -r` runs
   them for all packages (`pnpm test:all`).

### What goes into `packages/ui` (stage 1.2)

5. **Only code that `apps/guests` will need**, as listed in `guests-zone.md`: the app shell
   (`AppShell`, sidebar, topbar, `ChurchContextCard`, user menu, `NotificationBell`, `ThemeSwitch`,
   church-switched toast), auth and session glue (`lib/auth/*`, session client, JWT helper,
   permission checks), `lib/env` helpers, i18n setup plus shared messages, design tokens and
   `tokens/build.mjs`, and shared display components (`primitives.ts`, `empty-state`,
   `error-state`, `data-table`, `confirm-dialog`, `initials-avatar`, local date and time
   components, `guest-inactive-badge`, `inactive-reason-chip`, `person-tabs`, `report-timeline`).
   Code only the members app uses stays in `apps/members`. When unsure, leave it in the app: moving
   it later is cheap.
6. **The menu is data in `packages/ui`.** `packages/ui/navigation.ts` defines today's menu (label
   key, href, required permission, icon); the sidebar renders whichever menu it's given. Both zones
   will need the Members menu (`guests-zone.md` rule 10), which is why it's shared data and not app
   code. `packages/ui` never imports from an app.
7. **Messages are split by owner.** `packages/ui/messages/{en,es}.json` holds the shell's keys;
   each app has its own `messages/` for its pages. Each app's `i18n/request.ts` merges the two.
   `createMessagesDeclaration` keeps type-checking keys for both.
8. **Tokens.** `pnpm tokens --check` keeps working from the root and checks the moved files.

### Build, CI and deploy

9. **Docker build from the repo root.** `apps/members/Dockerfile`, built with
   `docker buildx build -f apps/members/Dockerfile .` from `web/`. It installs with the workspace
   lockfile, builds only `apps/members` and its packages (`pnpm --filter @ekklesiaio/members...
   build`), and copies Next's standalone output. With `outputFileTracingRoot` set to the repo root,
   standalone writes `server.js` to `.next/standalone/apps/members/server.js`; the final stage's
   `CMD` changes to match. Port 3000, env vars, `/api/health` and the image's behaviour stay the
   same. The image name doesn't change (`ekklesiaio/staff-app`, runtime names stay until `infra`
   Phase 11).
10. **CI per app, with path filters.** `.github/workflows/ci-members.yml` runs on changes to
    `apps/members/**`, `packages/**`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, the root
    `package.json` and itself, and runs today's checks for the members app and `packages/ui`
    (tests, `tsc --noEmit`, eslint, tokens check). `guests-zone.md` adds `ci-guests.yml` the same
    way. Deploys: if `infra` Phase 10's CD has landed, this spec moves the members deploy workflow
    to `deploy-members.yml` with the same path filters and the new Dockerfile path; if not, deploys
    stay manual (`ecs/deploy.sh`) and Phase 10 writes the workflows for this layout.
11. **Hooks and agent config follow the move.** `.githooks`, `.claude/hooks` (lint after edit),
    `.claude/skills` and the `CLAUDE.md`/`AGENTS.md`/`GEMINI.md` paths and commands are updated in
    stage 1.1. The workspace's `/servers` skill and `/browser-check` start the app the same way
    (`pnpm dev` from `web/`).

## Contracts

### `web`

- Root `package.json`: `"private": true`, `packageManager` as today, scripts `dev`, `build`,
  `start`, `test`, `smoke`, `tokens` (each `pnpm --filter @ekklesiaio/members <script>`, tokens on
  `@ekklesiaio/ui`), `test:all` (`pnpm -r test`), `lint` (`pnpm -r lint`).
- `apps/members/package.json`: name `@ekklesiaio/members`, today's dependencies, plus
  `"@ekklesiaio/ui": "workspace:*"`.
- `apps/members/next.config.mjs`: `transpilePackages: ['@ekklesiaio/ui']`,
  `outputFileTracingRoot: path.join(import.meta.dirname, '../..')`; everything else as today.
- `packages/ui/package.json`: name `@ekklesiaio/ui`, `"private": true`, `exports` by subpath
  (`./shell`, `./auth`, `./i18n`, `./components/*`, `./tokens/*`); React, Next, HeroUI and next-intl
  as `peerDependencies`.
- Acceptance: `pnpm build`, `pnpm test:all`, `tsc`, eslint and `pnpm tokens --check` pass; the new
  image passes `pnpm smoke`; the browser check compares the dashboard, a group, a report, a guest,
  members list and the user menu at 390, 1024 and 1440 px in both languages with screenshots from
  `main`, and they match.

### `infra`

- `compose.yaml`, service `staff-app`: `build: { context: ../web, dockerfile: apps/members/Dockerfile }`.
  Nothing else in the service changes.
- The web deploy workflow and the manual fallback in `DEPLOYMENT-ROADMAP.md` build with
  `-f apps/members/Dockerfile` from `web/`. `pnpm smoke <image>` stays the gate before a push.

## Later (not in this spec)

- `apps/guests`, the product switcher and the ALB path rule: `guests-zone.md`.
- Turborepo (build caching, `turbo prune`): only if builds get slow.
