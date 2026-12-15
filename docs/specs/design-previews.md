# Design previews (decisions)

**Status:** done (Dec 14, 2026 — `ekklesiaio/web#152`, `ekklesiaio/ekklesiaio#74`,
`ekklesiaio/design-canvas#22`, `ekklesiaio/design-canvas` archived). Handoff:
`web/docs/design/DESIGN-PREVIEWS.md`. Overview: `guests-product.md`.

Replaces the Claude Design canvas with **Storybook in the `web` workspace** (`apps/design`),
published per pull request to **Chromatic** for approval. A design is a story built from the real
components, tokens and messages, so an approved design is already part of the implementation and
nothing is drawn twice.

## Rules (decided)

### What is where

1. **`apps/design`** is a Storybook app in the `web` workspace (`@storybook/nextjs-vite`, named
   `@ekklesiaio/design`, `pnpm design` on port 6006, `pnpm design:build`). It is never deployed to
   AWS.
2. **Stories sit next to their component** (`*.stories.tsx` in `packages/ui` and `apps/*`), so a
   component and its states change in the same commit. `apps/design` holds only the Storybook
   config, decorators, fixtures, foundations pages and proposals. Colocated stories are excluded
   from `packages/ui` and `apps/members` tsconfigs and type-checked by `apps/design/tsconfig.json`
   so `apps/members/Dockerfile` never installs Storybook.
3. **Proposals** are designs for features not built yet:
   `apps/design/proposals/<spec-slug>/*.stories.tsx`, titled `Proposals/<Feature>/…`. They may use
   rough, local components. The implementation stage of the spec moves what it keeps into the app
   (with its stories) and deletes the proposal folder. A spec with a design names its proposal
   folder in its **Design** line.
4. **Stories render presentational (client) components with fixtures.** No network, no server
   actions, no auth-server or API calls: data comes from props and `apps/design/fixtures`, actions
   are Storybook actions, and workspace `"use server"` modules are stubbed in Storybook's Vite
   config. Pages that are server components aren't storied directly; their presentational parts are.
   Where a page mixes data loading and markup, the stage that needs a story splits it.

### Decorators and toolbar

5. **Every story is wrapped** in the same providers as the app (HeroUI, `next-themes` via a
   React 19 Storybook shim, `next-intl` with merged shell and app messages, TanStack Query with
   no network) plus a **session fixture**. Toolbar controls: locale `en`/`es`, theme light/dark,
   viewport `390`/`1024`/`1440`, and session (`elder` 1 or 2 churches, `smallGroupLeader`,
   `assimilationLeader`, `admin`), since menus and actions depend on permissions.
6. **Tokens come from the real CSS** (`styles/brand.css`, `styles/theme.css` via
   `apps/members/styles/globals.css`), never copied. Brand fonts are self-hosted via
   `@fontsource-variable/*`.
7. **Accessibility addon on** for every story (`a11y.test: "todo"`). Violations show in Storybook;
   CI doesn't fail on them yet (later, once the existing backlog is fixed).

### Chromatic

8. **Every pull request in `web` that touches `apps/**`, `packages/**` or the lockfile** publishes
   Storybook to Chromatic from GitHub Actions (`chromaui/action@v19`, `CHROMATIC_PROJECT_TOKEN` as
   a repo secret, skipped when empty), with **TurboSnap** (`onlyChanged: true`). The workflow posts
   the Storybook link and the review link on the PR.
9. **Snapshot budget (free tier, 5,000 a month).** By default each story is snapshotted at 390 and
   1440 px, light theme, Spanish (`mobileEs`, `desktopEs`). A story opts into more modes (`dark`,
   `en`, `tablet1024`) only when that mode changes its layout. A weekly check of usage goes in the
   handoff; if a month goes over, the default drops to 390 only.
10. **Approval.**
    - A design: the proposal PR is approved in Chromatic's review (UI Review) and then merged. The
      spec's *Design* line links the Chromatic build.
    - A code change: visual changes are accepted in Chromatic's UI Tests; the Chromatic check is
      required on `main` like CI. An unexpected change is fixed, not accepted.
11. **The baseline is `main`.** Chromatic's baselines follow merges to `main` (`autoAcceptChanges: main`).

### Moving off the canvas

12. **Canvas archived.** All 18 pages (503 boards) in `design-canvas/project/canvas.json` were
    already implemented in `packages/ui` and `apps/members` with zero drawn-but-unbuilt boards
    remaining. `ekklesiaio/design-canvas` was archived (read-only) with a final README pointer to
    `web/apps/design`.
13. **The first real proposal is `guests-zone.md`'s** (product switcher and the Guests sidebar),
    built under `proposals/guests-zone/` before that spec's web step.
14. **Browser checks stay** for flows (sign-in, saving, navigation between zones); Chromatic covers
    how components look. `/browser-check` drops screenshot comparisons that a story covers.

## Later (not in this spec)

- Interaction tests in stories (Storybook's Vitest addon) for forms and dialogs.
- Failing CI on accessibility violations once the backlog is fixed.
