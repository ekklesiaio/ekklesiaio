# Web monorepo (decisions)

**Status:** done (Dec 14, 2026 — `ekklesiaio/web#151`, `ekklesiaio/infra#43`). Handoff:
`web/docs/design/WEB-MONOREPO.md`. Overview: `guests-product.md`.

Turned `web/` into a pnpm workspace (`apps/members`, `packages/ui`) with zero user-facing changes,
so `apps/guests` (`guests-zone.md`) and Storybook (`design-previews.md`) can share the shell, auth
glue, i18n setup, design tokens, and common display components without publishing an internal package.

## Rules (decided)

### Layout
1. **Repo layout:** `apps/members/` (moved with `git mv` so `git log --follow` works), `packages/ui/`
   (`@ekklesiaio/ui`), root `pnpm-workspace.yaml` (`packages: ['apps/*', 'packages/*']` plus
   `allowBuilds`), private root `package.json` (workspace scripts only), single `pnpm-lock.yaml`,
   and `.github/`, `docs/`, `.claude/`, `.githooks/`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` at the
   repo root.
2. **No published package.** Apps depend on `"@ekklesiaio/ui": "workspace:*"` and compile its
   TypeScript source via Next.js `transpilePackages`.
3. **One version of each dependency** across the repo (single lockfile); Next.js, React, HeroUI,
   next-intl, and Tailwind upgrade for every app at once.
4. **Dev port stays 3001** for `apps/members`. Root scripts (`pnpm dev`, `pnpm build`, `pnpm test`,
   `pnpm smoke`, `pnpm tokens`) default to the members app / `@ekklesiaio/ui`; `pnpm test:all` and
   `pnpm lint` run across all workspace packages.

### `packages/ui` boundary
5. **Only shared code.** `packages/ui` holds the shell (`AppShell`, sidebar, topbar,
   `ChurchContextCard`, user menu, `NotificationBell`, church-switched toast), auth/session glue,
   `lib/env` helpers, i18n setup + shell messages, design tokens + `tokens/build.mjs`, and shared
   display components (`primitives.ts`, `empty-state`, `error-state`, `data-table`,
   `confirm-dialog`, `initials-avatar`, local date/time components, `guest-inactive-badge`,
   `inactive-reason-chip`, `person-tabs`). `report-timeline` stayed in `apps/members` because it
   depends on members-only components and API types. When unsure, leave code in the app.
6. **Menu as data.** `packages/ui/navigation.ts` defines the Members menu as data; the sidebar
   renders whichever menu it is given. `packages/ui` never imports from an app.
7. **Messages split by owner.** `packages/ui/messages/{en,es}.json` owns shell/shared namespaces;
   each app owns its page namespaces and merges both in `i18n/request.ts`. `next.config.mjs`
   configures both `createMessagesDeclaration` and `experimental.messages.path` with both directories
   so ICU precompilation and type-checking cover shared and app messages alike.
8. **Tokens.** `pnpm tokens --check` runs from the root and verifies `packages/ui/styles/{brand,theme}.css`
   (and the sibling `../landing/brand/theme.css` when checked out).

### Build, CI and deploy
9. **Docker build from repo root.** `apps/members/Dockerfile` builds from `web/`
   (`docker buildx build -f apps/members/Dockerfile .`) with `outputFileTracingRoot` at the repo
   root and `CMD ["node", "apps/members/server.js"]`. Runtime image/service names stay
   `ekklesiaio/staff-app` until `infra` Phase 11.
10. **CI per app with path filters.** `.github/workflows/ci-members.yml` runs on changes to
    `apps/members/**`, `packages/**`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`, root `package.json`,
    and itself.
11. **Hooks and agent config follow the move.** `.githooks/pre-push`, `.claude/hooks/*`,
    `.claude/skills/*`, and `infra` (`compose.yaml`, `DEPLOYMENT-ROADMAP.md`, `/deploy` skill) target
    `apps/members/Dockerfile` and workspace commands.
