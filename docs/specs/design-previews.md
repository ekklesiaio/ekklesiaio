# Design previews (cross-repo spec)

Replaces the Claude Design canvas with **Storybook in the `web` workspace** (`apps/design`),
published per pull request to **Chromatic** for approval. A design is a story built from the real
components, tokens and messages, so an approved design is already part of the implementation and
nothing is drawn twice. Any agent harness can work on it: it is plain code in git, with no sync
step and no publishing tool.

**Status:** drafted (Dec 12, 2026).

- **Depends on:** `web-monorepo.md` (done: `packages/ui` exists). Overview: `guests-product.md`
  (*Before the Guests specs*).
- **Repo handoffs (written per repo during `/build-spec`):**
  - `web/docs/design/DESIGN-PREVIEWS.md`
  - workspace (`ekklesiaio`): `CLAUDE.md`, `README.md`, skills; no handoff file
  - `design-canvas`: archived (no handoff file)
- **Branch name in every repo:** `feature/design-previews`.
- **Permissions:** none.
- **Design:** none; this spec replaces the design tool.

## Implementation order

1. **`web`**, three stages, one commit each:
   1. `apps/design` with Storybook, the decorators (rule 5), foundations pages (tokens, colours,
      typography, icons), and stories for the shared shell and display components in
      `packages/ui`.
   2. Chromatic: project, GitHub Action, TurboSnap, the snapshot budget (rules 8–10).
   3. `AGENTS.md` for `apps/design`, the handoff template's *Design* section, and stories for the
      members app's main presentational components (cards, rows, dialogs, forms).
2. **workspace** (after step 1 is reviewed): `CLAUDE.md` *Specs and handoffs* points to Storybook
   and Chromatic; `/canvas-pull` and `/canvas-push` removed; `/new-spec` and `/build-spec` say
   "proposal stories approved in Chromatic" where they said canvas; `README.md`.
3. **`design-canvas`** (last): a final README note pointing to `web/apps/design`, then archived on
   GitHub (read-only). The Claude artifact stays as it is, as history.

## Rules (decided, don't reopen)

### What is where

1. **`apps/design`** is a Storybook app in the `web` workspace (Storybook's Next.js Vite framework,
   latest major), named `@ekklesiaio/design`, `pnpm design` at the root (port 6006). It is never
   deployed to AWS.
2. **Stories sit next to their component** (`*.stories.tsx` in `packages/ui` and `apps/*`), so a
   component and its states change in the same commit. `apps/design` holds only the Storybook
   config, decorators, fixtures, foundations pages and proposals.
3. **Proposals** are designs for features not built yet:
   `apps/design/proposals/<spec-slug>/*.stories.tsx`, titled `Proposals/<Feature>/…`. They may use
   rough, local components. The implementation stage of the spec moves what it keeps into the app
   (with its stories) and deletes the proposal folder. A spec with a design names its proposal
   folder in its **Design** line.
4. **Stories render presentational (client) components with fixtures.** No network, no server
   actions, no auth-server or API calls: data comes from props and `apps/design/fixtures`, and
   actions are Storybook actions. Pages that are server components aren't storied directly; their
   presentational parts are. Where a page mixes data loading and markup, the stage that needs a
   story splits it.

### Decorators and toolbar

5. **Every story is wrapped** in the same providers as the app (HeroUI, `next-themes`, next-intl
   with the merged shell and app messages, TanStack Query with no network) plus a **session
   fixture**. Toolbar controls: locale `en`/`es`, theme light/dark, viewport 390/1024/1440, and
   session (elder, small group leader, `assimilationLeader`, admin; one church or two), since
   menus and actions depend on permissions.
6. **Tokens come from the real CSS** (`styles/brand.css`, `styles/theme.css` from
   `pnpm tokens`), never copied.
7. **Accessibility addon on** for every story; violations show in Storybook. CI doesn't fail on them
   yet (later, once the existing ones are fixed).

### Chromatic

8. **Every pull request in `web` that touches `apps/**`, `packages/**` or the lockfile** publishes
   Storybook to Chromatic from GitHub Actions (`chromaui/action`, `CHROMATIC_PROJECT_TOKEN` as a
   repo secret), with **TurboSnap** (`onlyChanged`) so only stories affected by the change are
   snapshotted. The workflow posts the Storybook link and the review link on the PR.
9. **Snapshot budget (free tier, 5,000 a month).** By default each story is snapshotted at 390 and
   1440 px, light theme, Spanish (Petra's language). A story opts into more modes (dark, English,
   1024) only when that mode changes its layout. A weekly check of usage goes in the handoff; if a
   month goes over, the default drops to 390 only.
10. **Approval.**
    - A design: the proposal PR is approved in Chromatic's review (UI Review) and then merged. The
      spec's *Design* line links the Chromatic build.
    - A code change: visual changes are accepted in Chromatic's UI Tests; the Chromatic check is
      required on `main` like CI. An unexpected change is fixed, not accepted.
11. **The baseline is `main`.** Chromatic's baselines follow merges to `main`; the first build of
    stage 1.2 accepts everything as the baseline.

### Moving off the canvas

12. **The canvas boards aren't ported.** They describe features the app already has, and the app
    is now the reference. The design system overview becomes the foundations pages (stage 1.1).
    Designs drawn but not built yet: stage 1.3 lists them by comparing the canvas boards with
    the app, and ports each one as a proposal only when its spec starts.
13. **The first real proposal is `guests-zone.md`'s** (product switcher and the Guests sidebar),
    built under `proposals/guests-zone/` before that spec's web step.
14. **Browser checks stay** for flows (sign-in, saving, navigation between zones); Chromatic covers
    how components look. `/browser-check` drops the screenshot comparisons that a story covers.

## Contracts

### `web`

- Root scripts: `design` (`pnpm --filter @ekklesiaio/design storybook`), `design:build`.
- `apps/design/.storybook/main.ts`: stories from `../../../packages/ui/**/*.stories.tsx`,
  `../../*/app/**/*.stories.tsx`, `../../*/components/**/*.stories.tsx` and `../proposals/**`;
  addons: essentials, a11y, themes.
- `apps/design/.storybook/preview.tsx`: decorators and toolbar globals per rule 5; Chromatic modes
  per rule 9.
- `apps/design/fixtures/`: sessions (one per role in rule 5), churches, members, guests, groups,
  reports; typed with the app's API types so a contract change breaks the fixture at `tsc`.
- `.github/workflows/chromatic.yml`: on pull requests with the paths in rule 8; `fetch-depth: 0`
  (TurboSnap needs history); `onlyChanged: true`; `exitZeroOnChanges: true` (the review decides,
  not the exit code).
- `ci-members.yml` runs `tsc` over stories too (they're part of each package's `tsconfig`).
- `docs/design/HANDOFF-TEMPLATE.md`: *Design* links the proposal folder and the approved Chromatic
  build; the progress log notes where the implementation differs from the proposal.

### workspace

- `CLAUDE.md` *Specs and handoffs*: the design source of truth is the approved proposal stories and
  their Chromatic build; remove the canvas link and the pull/push flow.
- Delete `.claude/skills/canvas-pull` and `canvas-push`; update the wording in `.claude/skills/`
  `new-spec`, `build-spec` and `browser-check`, and in `.agents/skills/` `build-spec`,
  `browser-check`, `pr-review-swarm` and `copilot-pr-review-swarm`; drop `design-canvas` from the
  repo lists in `.claude/skills/sync-main` and `workspace-status` (`hooks/register.tsx`). After
  the step, `grep -rn "canvas" .claude .agents CLAUDE.md README.md` finds only history.

## Later (not in this spec)

- Interaction tests in stories (Storybook's Vitest addon) for forms and dialogs.
- Failing CI on accessibility violations once the backlog is fixed.
