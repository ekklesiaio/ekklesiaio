# Nav regrouping (cross-repo spec)

The staff app's rail grew one feature at a time to 18 rows for an admin or elder: the landing page
(*For you*) sits inside a collapsible *Dashboard* group, two pairs of items look like duplicates
(*Prayer* / *Prayer & follow-up*, *Access* / *Staff access*), *Access* is a group of one, and a
leader needs two clicks to reach *Reports*. This spec replaces the collapsible groups with one flat
list under short section labels, so nothing is hidden and every page is one click away. From the
shell critique of Dec 13, 2026 (findings F8 and F9).

**Status:** won't do (Dec 13, 2026). Step 1's boards (design-canvas PR #21, closed unmerged)
showed the cost of showing everything: an admin's rail became 16 links under 3 labels, more than
fits the rail, and it read as too many options. The boards were taken off the canvas and web was
never started. The rail keeps today's collapsible groups, and `web-monorepo.md` and `guests-zone.md`
move today's menu. Critique findings F8 and F9 stay open; a fix should show fewer links, not more.
The rest of this file is the cancelled proposal, kept for the record.

- **Depends on:** `for-you.md`, `insights.md`, `care.md` (rule 55), `prayer-requests.md`
  (rule 22), `roles-and-permissions.md`. The shell from web PR #148 (the church card heads the rail).
- **Lands before** `web-monorepo.md` and `guests-zone.md` (both drafted): the menu they move into
  `@ekklesiaio/ui` is this one.
- **Repo handoffs (written per repo during `/build-spec`):**
  - `web/docs/design/NAV-REGROUPING.md`
  - `design-canvas`: boards only, no handoff.
- **Branch name in every repo:** `feature/nav-regrouping`.
- **Permissions:** none new. Every item keeps the check it has today, which is also its page's check.
- **No API change.** auth-server and members-api don't change.
- **Design:** Staff App canvas, page *Shell components*: a `nav` tweak on the `Sidebar` board and
  `ShellPreview` boards for each role (see Implementation order).

## Implementation order

1. **`design-canvas`**: add the `nav` tweak (`groups` | `sections`, default `groups`, today's
   look) to `Sidebar`, and boards on *Shell components* for admin/elder, leader and a role with no
   small group access, light and dark, 1440 and the 390 drawer, English and Spanish. Approved on the
   canvas before step 2.
2. **`web`**: the menu in `config/site.ts`, sections in `components/sidebar.tsx`, labels, breadcrumb
   root. After it merges, flip the canvas tweak's default to `sections` (its own canvas PR).

Sequential: step 2 builds what step 1 approves. No other repo.

## Rules (decided, don't reopen)

### Shape

1. **One flat list with section labels.** No collapsible groups: every link the caller can use is
   always visible. A section label is text, not a control (not a link, not a button), shown only when
   its section has at least one item for the caller. The top section has no label.
2. **Order inside the rail is the order below.** Items within a section keep the permission checks
   they have today, so each role sees the subset below.
3. **The highlighted item** stays the one whose `href` is the longest match for the path
   (`/care/calendar` highlights *Care calendar*, not *Care*).
4. **The drawer below 1024 px** shows the same list.
5. **Every item has an icon**, so the rail keeps one left edge (critique F13). The eight links that
   were group children (*Report status*, *People to check on*, *Leader activity*, *Prayer &
   follow-up*, *My activity*, *Reports*, *Users*, *Staff access*) get Heroicons outline icons,
   picked on the canvas in step 1; the items that have one keep it.

### The menu

6. **Admin and elder** (`smallGroups: all`):
   - (no label) **For you** (`/`) · **Conversations** · **Care** · **Care calendar** · **Prayer**
   - **This week:** **Report status** · **People to check on** · **Leader activity** ·
     **Prayer & follow-up**
   - **People:** **Members** · **Guests** (church setting `guestGroups`) · **Small groups**
     (`/groups`) · **Reports** (`/groups/reports`)
   - **Admin:** **Users** (`member: update`) · **Staff access** (`/dashboard/staff`)
7. **Leaders and deacons** (`smallGroups: view` without `all`):
   - (no label) **My groups** (`/`) · **Conversations** · **Care** · **Care calendar** · **Prayer**
   - **This week:** **People to check on** · **Prayer & follow-up** · **My activity**
   - **People:** **Small groups** · **Reports**
   (They hold no `members: all` or `guests: all`, so *Members* and *Guests* don't show, as today.
   No *Admin* section.)
8. **No small group access:** a single **Home** item (`/`), plus whatever else their permissions
   show, as today.
9. **Kept as today:** *Care calendar* stays its own item right after *Care* (`care.md` rule 55,
   not reopened); *Prayer* comes after them (`prayer-requests.md` rule 22); the badges (Conversations,
   Care) and the unread dot don't change; *My activity* is the leader's last *This week* item
   (`insights.md` rule 31).
10. **Supersedes** the menu shape in `for-you.md` rules 1–2 and the *under Dashboard* placement in
   `insights.md` rules 12, 30 and 31. The routes and the pages don't change.

### Labels (English / Spanish)

11. | Key | Before | After |
    |---|---|---|
    | Section: this week | (none) | **This week** / **Esta semana** |
    | Section: people | (none) | **People** / **Personas** |
    | Section: admin | (none) | **Admin** / **Administración** |
    | `Nav.groups`: the `/groups` item, its tab title and `groupsBreadcrumb` | Groups / Grupos | **Small groups** / **Grupos pequeños** |
    | Home for no small group access, and the breadcrumb root | Dashboard / Panel | **Home** / **Inicio** |

    `Nav.groupsList` (*List* / *Lista*) goes: the item uses `Nav.groups`. The *Dashboard* / *Panel*
    and *Access* / *Acceso* group labels go. Tab titles follow the menu labels. Other labels don't
    change.
12. **Section label style:** 12px, semibold, `text-muted-on-dark`, sentence case (not uppercase),
    aligned with the item text, 16px above the section's first item and 4px below the label. The
    rail's other styles don't change.

## Contracts

- **`web`**: `NavItem` loses `items` (and `NavChildItem` goes); it keeps `requires`, `unless` and
  `feature`, and gains `section?: "week" | "people" | "admin"` (absent = the top section). `icon`
  stays required; `NavIconName` grows by the eight icons of rule 5. *People to check on* and
  *Prayer & follow-up* are one entry each with `requires: { smallGroups: ["view"] }` (admins and
  elders hold `view` too), so the This week order is *Report status* (`all`) · *People to check on*
  (`view`) · *Leader activity* (`all`) · *Prayer & follow-up* (`view`) · *My activity* (`view`,
  `unless: { smallGroups: ["all"] }`, or full roles would get a link to a 404). The home items:
  *For you* (`all`), *My groups* (`view`, `unless: all`), *Home* (`unless: view`), as today.
  `getVisibleNavItems()` returns a flat list; the sidebar
  groups consecutive items by `section` and renders the label from the `Nav` namespace
  (`sectionWeek`, `sectionPeople`, `sectionAdmin`). The role-specific home is one item per role
  (`dashboardForYou`, `dashboardMyGroups`, `dashboard`), chosen by the same checks as today.
  `Disclosure` leaves the sidebar. No new client namespace (`Nav` already ships).
- **`design-canvas`**: `Sidebar` tweak `nav` (`groups` | `sections`), and its `user` tweak gains
  `none` (no small group access: Home, Conversations and whatever else that role shows).
  `ShellPreview` gains `user` and `nav` props and passes both through (today it hardcodes
  `user="admin"`).
- No events, payloads, routes, flags or migrations.

## Later (not in this spec)

- Collapsing the rail to icons between 1024 and 1280 px (critique F16).
- Where the Guests product's menu and the product switcher sit (`guests-zone.md` rules 10–11): its
  *Members menu* is this one.
- A help entry in the account menu (critique F17).
