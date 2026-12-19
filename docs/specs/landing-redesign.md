# Landing page redesign (cross-repo spec)

Rebuilds the home page of ekklesiaio.com (`landing/`, `/es` and `/en`) so it shows the product
that exists instead of a generic SaaS template. Same brand, same waitlist; new structure, new
copy, real screens and real people.

**Status:** plan reviewed with Luis (Dec 18, 2026). Stage 0 (critique, `PRODUCT.md`, plan) done;
stage 1 (copy) next.

- **Why:** the critique of Dec 17 (22/32, written up in `landing/docs/LANDING-REDESIGN.md`)
  found the page reads as AI-built: every section is eyebrow + serif H2, a 6-card icon grid, a 01–04 steps band, a
  floating made-up dashboard, Mission/Vision cards, and an "AI insights" section bigger than
  anything built. Meanwhile the staff app has For you, People to check on, Leader activity,
  conversations, prayer & follow-up and care, none of which the page names.
- **Product truth:** `landing/PRODUCT.md` (written Dec 17) and `web/PRODUCT.md`. They say what
  can be claimed, what is next (Guests) and what is planned (AI).
- **Repos and branches:** `landing` (the page) and `web` (the brand guide's Marketing section
  only). No API or auth change. This spec merges on its own. In `landing`, `feature/landing-redesign`
  (PR #24) stays open until the redesign is done: each stage is a small PR into it, and it merges
  to `main` once at the end (decision 10). The `landing` files this spec cites (`PRODUCT.md`,
  `docs/LANDING-REDESIGN.md`) live on that branch until then.
- **Handoff:** `landing/docs/LANDING-REDESIGN.md`: progress log, the Dec 17 critique findings
  (F1–F21) and how to resume.
- **Also in this PR's siblings:** `landing/PRODUCT.md` (new) and `web/PRODUCT.md` (the
  leader-assistant role, the voice, notifications, first leader feedback).

## Decisions (Dec 17, 2026)

1. **The brand stays.** Navy, gold, paper, Newsreader and Figtree from `brand/theme.css`.
   Adjusting a colour or type size is allowed with a clear reason, as a token change in `web`;
   a new visual identity is out of scope. (A look round was run and cancelled for this reason.)
2. **Structure: the report is the page.** The page follows the leader's weekly report, the
   product's real core: *the meeting → attendance → what the group shared → submit*. The hero
   walks through the first three steps beside a real report screen, with the waitlist form as
   its own block below them (decision 13). The sections below follow the leader's side, then the
   elders' side, each titled by what it says. (Chosen from three dealt structures;
   seed reference `seed:bf8664eef2a09d95`. The others were "one person's story" and "voices
   first"; parts of both are reused below.)
3. **Spanish first.** Latin American churches are the primary audience; copy is written in Spanish
   first, then English. Both complete; no `[ES TODO]` left at ship.
4. **Built, next, planned, each labelled.** Members features are shown as they exist. Guests is
   "next". AI is "planned": prayer suggestions, report summaries, suggested people to contact,
   and an MCP connector for churches' own agents. AI gets no nav link and no feature grid.
5. **Real screens only.** Every product image is a screenshot of the staff app taken from the
   local seed data (confirmed not real people), never an invented mockup. The names on them are
   example data (decision 9).
6. **Real people, with permission.** Approved: naming Ministerio Cristiano Petra, Petra Managua
   (full name *Iglesia Bíblica Petra Managua*, decision 16)
   and Petra Carretera Sur (Pastor Hamilton confirmed Carretera Sur on Dec 18); a quote from Pastor Hamilton; testimonials from small-group leaders
   with real names and photos; photos of Luis and Petra groups. **One exists:** Francisco
   Morraz's message about the elders' follow-up (in `landing/PRODUCT.md`, used in section 3; he
   agreed to have it shared with his name, Luis, Dec 18). The rest don't exist yet: the page ships without them and adds
   them when they arrive (slots designed in, hidden when empty). Never draft a quote for anyone.
7. **Voice: honest about weakness, with mercy.** The page names what really happens (reports
   arrive late or not at all, follow-up slips, someone who needed care goes unnoticed), as the
   reality of regular people, almost always unpaid volunteers with their own burdens, doing their
   best. Behind it is Matthew 9:36–38: the harvest is plentiful and the laborers are few. A lot of
   work, a lot of need, few people willing to step in; the page speaks with compassion for the
   people in the groups and for the few leaders carrying them. Never blame; the product's answer
   is help, not supervision. Use the app's words: *Para ti*, *Personas para contactar*, *Estado de reportes*,
   *Oración y seguimiento*, *cuidado*, *grupo pequeño*, *anciano*, *líder*.
8. **The product helps at two levels, leader first.** It is not only "information for the elders
   so the elders call". At Petra it proved most valuable as an assistant to each group leader:
   filing the report shows them who has stopped coming and their earlier prayer requests to
   update, which prompts a call to ask how things are going, and they log care as they report.
   The page tells that before the elders' side. (Luis, Dec 17.) Pastors and elders are still the
   ones who decide whether the church joins; the page speaks to them second, not less.

## Decisions (Dec 18, 2026, from the plan review)

9. **Example data, labelled.** Names, groups and places on every product screen are invented, so
   none matches a real Petra group, person or home, and each screen carries a small *Datos de
   ejemplo* / *Example data* caption. No screen is framed as a real church's report ("Así
   reporta un líder…", not "un líder de Petra Managua").
10. **Small PRs into the branch.** The new page is built on `landing` `feature/landing-redesign`,
    which stays open until the redesign is done (Luis, Dec 18). Each stage is a small PR into it,
    with its own Vercel preview; the branch merges to `main` once, at the end, so the live page
    doesn't change before then. No hidden preview route. Old and new message keys live side by
    side while sections are rebuilt; the last stage deletes the old sections and keys. (This
    replaces the hidden `/[locale]/preview` page decided earlier the same day.)
11. **Screenshots after the pending step.** The "update what's pending" report step ships before
    the new page. Screenshots are taken once it is in production, the hero shows it, and the
    page presents it as built (section 2), not as coming. If it slips, it stays in section 4 as
    *Próximamente* and screenshots are taken from today's flow.
12. **People and places.** Naming pastors, leaders and where groups meet is more sensitive in
    Nicaragua than elsewhere. Every person named or pictured gives written permission knowing the
    page is public and indexed (kept privately, not in a repo). No children in photos; no house
    exteriors, street signs or anything that shows where a group meets.
13. **The hero form is its own block.** Steps 1 to 3 of the report (*La reunión*, *Asistencia*,
    *Lo que compartió el grupo*) walk through the report beside the phone; the waitlist form sits
    right below them with its own short line, not as a fourth step. The step names don't appear
    as section labels below the hero; each section gets a title that fits what it says.
14. **One italic, in the H1 only.** *del domingo.* stays in italic Newsreader at weight 400, as
    `web/docs/design/BRAND.md` allows for the one flourish. Every other heading on the page is
    plain, and no other italic tails are added.
15. **Three header links,** in page order: *Nuestra historia* · *Para líderes* · *Para pastores*.
    No *Cómo funciona*: the hero already shows how it works.
16. **The church's full name on first mention.** *Iglesia Bíblica Petra Managua*, as the church's
    own site gives it, the first time the church appears on the page (the hero line and the
    founder story); *Petra* after that. In English the name stays in Spanish. The founder story's
    current "Iglesia Petra, en Managua" (`story.p1`, `story.p3`) changes in the copy step.

## The page, top to bottom

**Header.** Wordmark, links *Nuestra historia* · *Para líderes* · *Para pastores* (decision 15),
language switcher, CTA. No AI link. Links show from 768px up, as today; they must fit on one line
at 768 and 1024px in both languages.

**Hero (first viewport).**
- H1 kept: *"Ve lo que sucede más allá del domingo."* / *"See what's happening beyond Sunday."*
  Only *del domingo.* / *beyond Sunday.* is italic, at weight 400 (decision 14).
- One plain line instead of the pill badge (decision 16): *Nació en la Iglesia Bíblica Petra
  Managua, donde se usa cada semana.* / *Born at Iglesia Bíblica Petra Managua, where it's used
  every week.* One line on a computer, two on a phone.
- One short lead naming both levels: reporting on Tuesday night reminds the leader who hasn't
  come and what they were praying for; on Wednesday the elders see where they're needed.
- The phone screen carries the *Datos de ejemplo* caption (decision 9).
- The first three report steps (*La reunión*, *Asistencia*, *Lo que compartió el grupo*) as a
  short vertical walkthrough beside the phone, plain text, not links.
- Right below them, the waitlist form as its own block with one short line (today's
  `WaitlistForm`, `source="hero"`, unchanged) (decision 13).
- Beside it, a phone showing the real *Nuevo reporte* screen: the "update what's pending" step
  once it ships (decision 11), otherwise step 1. This screenshot is the mobile LCP: `next/image`
  with `priority` and explicit `sizes`, about 60 KB as WebP or AVIF.
- Below 768px: H1, lead, form, then the phone, then the three steps. No row of links.

**1 · Nuestra historia: where this came from.** The founder story, now second on the page: Iglesia
Bíblica Petra Managua (full name, decision 16), ten years as a leader and elder, the WhatsApp/Excel/Docs reports, Acts 6. Set as a signed
first-person letter with a photo slot (Luis, or a Petra group). The headline comes from the
story's own content, not a slogan. The current Problem section's content stays, rewritten with
mercy and folded in here: in many churches reports don't get sent, follow-up slips and someone
who needed care goes unnoticed, not because leaders don't care but because they are volunteers
doing their best with their own burdens (Luis's own "we sometimes let follow-up slip" already
sets that tone). The two Problem panels go as a layout; their truth stays.

**2 · Para líderes: an assistant for each group leader.** The heart of the page. Shown on the real
screens, in the order a leader meets them while reporting:
- *Una persona a la vez* ("the meeting, church on Sunday, and a note if something needs care")
  or *Lista rápida*.
- The people who haven't been coming, shown right there.
- The prayer requests they shared before, asking for an update. This is what prompts the call:
  "¿cómo sigue tu mamá?"
- Logging care in the same moment, on noticing someone didn't come.
- The "update what's pending" step at the start of the report, once it is in production
  (decision 11).
- Then the support around it: reminders, drafts that are never lost, answering an elder's question
  about their report, *Mi actividad* ("for encouragement, never a ranking").

Slot for leaders' testimonials with name and photo; this is where they carry most weight.
Before writing this section's copy, check each claim against the current report flow in `web`
(what is shown at report time today) so nothing planned is presented as built.

**3 · Para pastores: what reaches pastors and elders.** What reaches church leadership, told
as the journey of one prayer request, one full-width band per step, each with its real screen
and a day. The leader starts it and stays in it:
1. Tuesday night: the leader adds it to the report.
2. Wednesday: it appears in *Oración y seguimiento*; copy it to the church's WhatsApp group.
3. Wednesday: *Para ti* shows the week line and *Personas para contactar*.
4. Thursday: an elder asks the leader in a conversation; the leader gets a push and an email and
   replies. Submitting a report, sharing a care entry with the elders, or posting in a report or
   care-log conversation notifies the other side, which is what keeps follow-up moving. **Francisco Morraz's quote sits here** (with his permission): the
   elders' follow-up helped him, and conversations are more fluid and on time.
5. Thursday: the elder logs care; the person is marked as contacted.
6. Next Tuesday: filing the next report, the leader is asked for an update on that request.

The privacy line from the app, near this section, quoted exactly as the app has it today
(*"Las observaciones y conversaciones solo las ven administradores, ancianos y los líderes del
grupo."*); check its English twin in `web` too. Then *Estado de reportes* and *Actividad de líderes*,
briefly, as "how the groups are doing this week". Slot for Pastor Hamilton's quote.

**4 · Lo que viene: what's next.** Short, clearly labelled blocks:
- *Próximamente, para líderes:* only if the "update what's pending" step hasn't shipped by
  launch (decision 11); otherwise it is in section 2 as built.
- *Próximamente:* the Guests product (welcome table, Sunday attendance, follow-up of first-time
  visitors).
- *Planeado:* the AI features in decision 4, plus the three trust promises kept from today's page
  (optional, people decide, never used to train models). One example card at most: today's
  suggested prayer request with Edit / Approve.

**Submit: join the list.** The closing form (second `WaitlistForm`, same component), and an honest
line about what happens next: one email when we launch; nothing else is promised until launch,
onboarding and pricing are decided. Leave room in the layout for a second call to action (a
pilot signup) so it can be added later without another layout pass.

**Footer.** Unchanged.

**Page budget.** About 6 screenshots per language across the whole page, and at 390px each
language at most about 9.5 phone screens tall (was about 15, F17). The first budget was about 8;
Luis raised it to 9.5 on Dec 18, 2026, because reaching 8 meant cutting the leaders' screenshot
and the honest "not built yet" lines, and chose cuts that repeat other parts of the page instead
(`landing/docs/LANDING-REDESIGN.md`, stage 5). If the journey in section 3
doesn't fit, it becomes 4 steps in one band: Tuesday report; Wednesday *Para ti* and *Oración y
seguimiento*; Thursday conversation and care; next Tuesday's update.

**Removed:** the Problem panels, the 6-card Features grid, the 01–04 How it works band, the
Philosophy section with Mission/Vision, the AI 2×2 grid and its nav link, the made-up "Group
reports" and "Weekly insights" cards. Eyebrow labels on at most two sections.

## Screens and assets

- **Screenshots** from the local staff app (`web`, port 3001) with seed data, in both languages
  (the app's language follows the user setting), at phone width for leader screens and desktop
  width for elder screens. Stored under `landing/public/screens/{es,en}/`, as WebP with width
  and height set, lazy-loaded below the fold (the hero screenshot loads first, see above).
  Taken after the "update what's pending" step is in production (decision 11). A short `landing/docs/SCREENS.md` says how to
  retake them when the app changes.
- **Optional, `members-api`:** nicer seed group names than "GP - #1" make better screenshots.
  Only if cheap; not required. Names and addresses stay invented and don't match a real Petra
  group or home (decision 9).
- **From Luis** (each one fills a slot; none blocks the release): photos of Luis and of a Petra
  group meeting; Pastor Hamilton's quote; leaders' testimonials with names and photos, with
  written permission for each, kept privately. Francisco Morraz has agreed to share his comments, lightly cleaned up (no @ mention, accents)
  and translated into English (Luis, Dec 18); his photo comes later.

## Implementation order

0. **Before stage 1.** Merge this spec (landing PR #24 stays open as the build branch). In `web`, add one line at
   the top of `docs/design/BRAND.md` → *Marketing*: "Under revision, see
   `docs/specs/landing-redesign.md`", so no one builds from the pill eyebrow, floating mockups and
   alternating bands it prescribes today. (The hero form, the italic and the header links were
   settled on Dec 18: decisions 13 to 15, and the Petra line: decision 16.)
1. **`landing`: copy first.** Spanish copy for every section, then English, in
   `messages/{es,en}.json`, as new keys beside the old ones (decision 10). Include `meta.title`,
   `meta.description` and `og.subline` (they still say "Reportes de grupos pequeños…" with em
   dashes, F11), and carry `story.stewardship` and `story.nameNote` (added Dec 17) into section 1.
   Split `es.json` `hero.titleEm` (today *más allá del domingo.*) so only *del domingo.* is
   italic (decision 14); `en.json` already has *beyond Sunday.*
   **Luis approves the copy before layout starts.**
2. **`landing`: hero and header,** in a PR into `feature/landing-redesign`. The header fits on one
   line at 768px with the logo, three links, the EN/ES switcher and the button; if not, the links
   show from 1024px and `scroll-padding-top` is rechecked. Screens are placeholders sized like the final
   screenshots until stage 4.
3. **`landing`: sections 1 to 4 and the closing form.** One PR per section into the branch, each
   with its Vercel preview.
4. **`landing`: screenshots.** Once the "update what's pending" step is in production (decision
   11): capture, crop, convert, both languages (`SCREENS.md`).
5. **`landing`: finish and merge.**
   - Check against the acceptance checks below.
   - Update the OG image and the social images in `web/docs/design/brand/social/` if the hero
     text or badge changes; the confirmation email uses the same single form phrase (F15).
   - Update `docs/DESIGN.md` and `CLAUDE.md`.
   - Delete the old sections and their keys, then merge `feature/landing-redesign` (PR #24) to
     `main`. Old anchors (`#how-it-works`, `#features`, `#ai-insights`) go with them; shared links with
     them land at the top of the page.
6. **`web`: brand guide.** Rewrite `docs/design/BRAND.md` → *Marketing* to match what shipped.
   Tokens only if stage 5 found a reason to change one.

## Acceptance checks

- Critique rerun at least 27/32, with heuristics 2 and 8 at 3 or more. Detector: no eyebrow on
  every section, no icon tiles, no italic tail other than the H1's (decision 14).
- At 390px, each language is at most about 9.5 phone screens tall.
- Lighthouse mobile performance at least 86 (today 86 to 87), accessibility and SEO 100; checked at
  360, 390, 768, 1024 and 1440, both languages, keyboard and contrast.
- `npm run check:messages` passes; no `[ES TODO]` left.
- Every product claim on the page traces to a built, next or planned line in `landing/PRODUCT.md`.
- Every product screen carries the example-data caption; every person named or pictured has
  written permission on file.
- A Playwright smoke test (listed as a follow-up in `landing/CLAUDE.md`): both forms submit on a
  preview, header links land on real sections, `/es` and `/en` render.
- After launch: count signups per `source` (hero, cta) and `status` in the `waitlist_signups` table for the
  four weeks before the branch merges, and compare with the four weeks after (query in
  `landing/docs/LANDING-REDESIGN.md`). The project stays on Vercel's Free plan, which records page views
  but not custom events, so `waitlist_submit` gives no counts; its `track()` call stays (Luis, Dec 18).

## Open decisions

- Where Matthew 9:37–38 appears, if quoted: in the founder letter beside Acts 6, or as the close
  above the final form ("pray earnestly to the Lord of the harvest to send out laborers"). One
  place only, with each translation named and its copyright notice shown (RVR1960 in Spanish;
  the English translation is still to choose).
- Whether `landing/docs/design/landing-page.dc.html` (the old approved design) is archived or kept as
  history.
