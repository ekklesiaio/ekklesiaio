# Guests zone (cross-repo spec)

Adds the guests front-end, `web/apps/guests`, served under `/guests` on the same origin as the
members app (Next.js multi-zones). It also adds the `guests` product and the product switcher. The
guest pages move into it **as they are, still backed by members-api**: no data moves in this spec.
So this proves the zone mechanics (ALB path rule, one session cookie, one PWA, cross-zone links,
sign-in) on their own, before `guests-foundation.md` moves guest data to `guests-api`.

**Status:** drafted (Dec 12, 2026).

- **Depends on:** `web-monorepo.md` and `design-previews.md` (done), `infra` Phases 10 and 11 (Terraform and
  CD, `guests-product.md` *Before the Guests specs*), `multi-tenancy.md` (rules 19–20:
  products), `roles-and-permissions.md`, `guest-small-groups.md`, `inactive-guests.md`.
  Overview: `guests-product.md`.
- **Repo handoffs (written per repo during `/build-spec`):**
  - `auth-server/docs/GUESTS-ZONE-HANDOFF.md`
  - `web/docs/design/GUESTS-ZONE.md`
  - `infra`: `compose.yaml`, ECS/ALB runbook in `DEPLOYMENT-ROADMAP.md`
- **Branch name in every repo:** `feature/guests-zone`.
- **Permissions:** no new resource or action. `productOf` maps a resource to a **list** of products;
  new product `guests`; new church role `assimilationLeader`.
- **Design:** Storybook proposal `web/apps/design/proposals/guests-zone/` (`design-previews.md`
  rule 13): the product switcher in the sidebar (desktop) and the header (mobile), and the Guests
  zone sidebar, with the session fixtures for each role in rules 11–12. **Approved in Chromatic
  before the `web` step starts**; that step turns the proposal into `packages/ui` components.

## Implementation order

1. **`auth-server`**: multi-product `productOf`, the `guests` product, `assimilationLeader`, CLI
   `set-church-products`. Small and on its own.
2. **`web`** (can run in parallel with step 1: the contract below fixes the product names, the role
   name and the session shape, which doesn't change; needs the proposal approved in Chromatic):
   1. `apps/guests` with the guest pages moved from `apps/members`, local forwarding, cross-zone
      links. Members-only churches work as today.
   2. The `guests` product in the shell: product menus, switcher, landing, `ekk_product` cookie.
3. **`infra`** (after step 2.1 is reviewed, since it needs the Dockerfile): `web-guests` in compose;
   then in Terraform an ECR repo, an `ecs-service` module instance, target group and the ALB rule;
   and a CD workflow in `web` for the guests app. The ALB rule goes live **with** the members image
   that no longer has `/guests` pages (rule 14).

## Rules (decided, don't reopen)

### Products and roles

1. **A resource belongs to one or more products.** In
   `auth-server/src/permissions/statements.ts`, `productOf` maps each resource to
   `readonly Product[]`, `Product = 'members' | 'guests'`. A resource is granted when the church's
   `organization.products` holds **at least one** of them:
   - `guests`, `ownProfile`, `invitation`, `member`, `adminAccounts`: `['members', 'guests']`.
   - Every other resource (`members`, `smallGroups`, `smallGroupReports`, `careLog`, `care`,
     `prayerRequest`, …): `['members']`.
   A Guests-only church can therefore manage its users and guests, and nothing of Members.
2. **`organization.products` is the only switch.** Default `['members']`. No env var flag. Turning
   Guests on is `pnpm cli set-church-products --church <slug> --products members,guests`.
3. **`assimilationLeader`** is a new church role: `guests: ['all', 'view', 'search', 'create',
   'update', 'deactivate', 'reactivate']`, `ownProfile: ['update']`. `admin` and `elder` keep what
   they have. The volunteer roles (`welcomeVolunteer`, `followUpVolunteer`) come with
   `guests-assimilation.md`.

### Zones

4. **`apps/guests`** is a Next.js 16 app with `basePath: '/guests'`, `output: 'standalone'`, its
   own Dockerfile (`apps/guests/Dockerfile`, built from the repo root like the members app),
   `/guests/api/health`, and the shell from `@ekklesiaio/ui`.
5. **The guest pages move, and nothing else.** `/guests`, `/guests/new`, `/guests/[id]`,
   `/guests/[id]/edit` and `/guests/[id]/timeline`, with their actions and components, move from
   `apps/members/app/(app)/guests` to `apps/guests/app/(app)`. They keep calling the same
   members-api endpoints with the same JWT. Guest pickers and dialogs inside groups and reports
   (search, add guest to a group) stay in `apps/members`: they are part of a group's pages.
6. **Same origin, one PWA.** Production serves both zones on `members.ekklesiaio.com`: the ALB sends
   `/guests` and `/guests/*` to `web-guests`, everything else to `staff-app`. One session cookie;
   `/api/auth/*` stays in the members zone. `manifest.ts` and `public/sw.js` stay in
   `apps/members` (scope `/`). The guests zone links the same manifest and icons by absolute path
   and never registers a service worker of its own. Push notification links into `/guests/*` open
   the guests zone.
7. **Cross-zone links and redirects are full page loads.** A link between zones is a plain `<a>`,
   never `<Link>`; a redirect between zones uses an absolute URL built from the request's origin,
   since `redirect('/x')` inside `apps/guests` would add the `/guests` base path. This covers every
   link into `/guests/*` from the members zone (group cards, rosters, reports, conversations, the
   dashboard cards, prayer and care entries, person tabs, the timeline) and every link out of
   `/guests/*` (groups, reports, members, sign-in, My profile).
8. **Sign-in lives in the members zone.** `apps/guests/proxy.ts` redirects a request with no session
   cookie to `/sign-in?next=<path with /guests>`; it has no public pages. Church switching
   (`?church=`) and the church-switched toast work in both zones through the shared shell.
9. **Locally, members forwards `/guests`.** `apps/members/proxy.ts` adds `/guests` and
   `/guests/:path*` to `config.matcher` (written like `/api/auth/:path+`, because the existing
   `.*\..*` exclusion would skip `/guests/_next/static/*`), and forwards them to
   `process.env.GUESTS_APP_URL` at run time, **before** any session redirect, as with `/api/auth/*`
   (never `rewrites()`, which are frozen at build). When `GUESTS_APP_URL` is unset, `/guests*`
   returns 404. Root `pnpm dev` runs both apps (members on 3001, guests on 3002); the stack is used
   through 3001. If hot reload doesn't pass through the forwarding, a reload is acceptable; the
   handoff records it.

### Menus and the switcher

10. **The current product comes from the URL and the church.** In the guests zone the current product
    is `guests` when the active church has `guests`, else `members` (for a Members-only church the
    guest pages are part of Members, as today). Everywhere else it is `members`. The sidebar shows
    only the current product's menu (both menus are data in `@ekklesiaio/ui`).
    - **Members menu**: today's menu (as `nav-regrouping.md` leaves it). Its *Guests* item is shown only when the church **doesn't**
      have the `guests` product (then guests belong to the Guests menu).
    - **Guests menu** (this spec): *Guests* (`/guests`). `guests-assimilation.md` adds more.
11. **The switcher shows only to people with more than one product.** For the active church: the
    church has both products, the user holds `guests:view`, and the user holds at least one
    permission on a resource whose `productOf` is `['members']` only. Desktop: top of the sidebar,
    above the church card. Mobile: in the header next to the church. Choosing a product is a full
    page load to `/` or `/guests`.
12. **Landing.** The switcher (and any visit to a zone) sets `ekk_product=members|guests`
    (`Path=/`, `SameSite=Lax`, a year). After sign-in, and on `/` of the members zone: a user whose
    only product is Guests goes to `/guests`; a user with both goes to the product in
    `ekk_product` (default Members); everyone else stays. An `assimilationLeader` or anyone in a
    Guests-only church never sees the switcher and lands on `/guests`.
13. **Members-only churches see no difference** apart from the URL bar staying the same: same menu,
    no switcher, same guest pages at the same paths.

### Deploy

14. **Order in production.** Deploy `web-guests` (ECS service up and healthy, behind its target
    group, no rule yet) → deploy the members image without guest pages and add the ALB rule in the
    same window. Rollback: remove the rule and redeploy the previous members image.
15. **Costs ~$7/mo more** (one 0.25 vCPU / 0.5 GB ARM task; same ALB).

## User-facing copy (en / es)

| Key / Element | English | Spanish (*tú*) |
| --- | --- | --- |
| Product: Members | Members | Miembros |
| Product: Guests | Guests | Invitados |
| Product switcher aria-label | Switch product | Cambiar de producto |
| Guests menu: list | Guests | Invitados |
| Role label: `assimilationLeader` | Assimilation leader | Líder de asimilación |

## Contracts

### `auth-server`

- `src/permissions/statements.ts`:
  - `export type Product = 'members' | 'guests';` and `export const products: readonly Product[]`.
  - `export const productOf: Readonly<Record<string, readonly Product[]>>` per rule 1.
  - `permissionsFor(roles, products)` keeps a resource when
    `productOf[resource]?.some((p) => products.includes(p))`.
  - `isAdminAccount(roles)` passes every product to `permissionsFor`.
  - `assimilationLeader` in `churchRoles` per rule 3.
- Session and JWT: shapes unchanged (`church.products` is already in the session; the JWT stays
  `{ sub, church?, roles, perms }`).
- CLI (`src/scripts/cli.ts`): `set-church-products --church <id-or-slug> --products <list>`
  (validates against `products`, at least one); `create-church` accepts `--products` (default
  `members`).
- No migration: `organization.products` (`text[] NOT NULL DEFAULT '{members}'`) exists.
- Tests: `permissionsFor` for Members-only, Guests-only and both; `assimilationLeader` in each.

### `web`

- `packages/ui`: `Product` type and `currentProduct(pathname, church)`; `navigation.ts` gains the
  Guests menu; `ProductSwitcher`; `productsFor(session)` (rule 11); `landingPath(session, cookie)`
  (rule 12); `lib/auth/roles.ts` adds `assimilationLeader` with its label.
- `apps/members`: guest pages removed; `proxy.ts` forwarding (rule 9); links into `/guests/*` as
  `<a>` (rule 7); landing on `/` (rule 12). Env: `GUESTS_APP_URL` (optional; local only).
- `apps/guests`: name `@ekklesiaio/guests`, `basePath: '/guests'`, dev port 3002. Env:
  `AUTH_SERVER_URL`, `APPLICATIONS_MEMBERSHIP_API_URL` (same meaning as in the members app).
- `.github/workflows/ci-guests.yml`: as `ci-members.yml` (`web-monorepo.md` rule 10), on
  `apps/guests/**` and the shared paths.
- Browser checks: an elder in a church with both products (switcher, both menus, landing from the
  cookie, links both ways, church switch in each zone); a small group leader in a Members-only
  church (no switcher, guest pages from a group and back); an `assimilationLeader` (lands on
  `/guests`, no Members items); signed out at `/guests/<id>` (sign-in, then back to the guest).
  390, 1024, 1440 px, both languages.

### `infra`

- `compose.yaml`: `web-guests` service (`build: { context: ../web, dockerfile:
  apps/guests/Dockerfile }`, image `ekklesiaio/web-guests:local`, internal port 3000, healthcheck
  `/guests/api/health`, same env as `staff-app`); `staff-app` gets
  `GUESTS_APP_URL=http://web-guests:3000` and depends on `web-guests`.
- AWS, in Terraform (`terraform/envs/prod`, Phase 11's modules): ECR `ekklesiaio/web-guests`; an
  `ecs-service` instance `web-guests` (0.25 vCPU / 0.5 GB, ARM, same subnets and security groups as
  the members web service); target group with health check `/guests/api/health`; listener rule on
  the HTTPS listener, paths `/guests` and `/guests/*`, priority above the default. The rule is its
  own resource behind a variable, so rule 14's order is two applies.
- CD: `web/.github/workflows/deploy-guests.yml`, the same as the members app's deploy workflow,
  with `ci-guests.yml`'s path filters.

## Later (not in this spec)

- Moving guest data to `guests-api`: `guests-foundation.md`.
- `app.ekklesiaio.com` with a redirect from `members.ekklesiaio.com`: a later `infra` step (after
  the Guests foundation; not in the roadmap yet).
- A search across products (members and guests).
