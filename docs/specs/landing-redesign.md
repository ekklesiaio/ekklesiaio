# Landing page redesign (cross-repo spec)

Rebuilds the home page of ekklesiaio.com (`landing/`, `/es` and `/en`) so it shows the product
that exists instead of a generic SaaS template. Same brand, same waitlist; new structure, new
copy, real screens and real people.

**Status:** draft for review (Dec 17, 2026). Not started.

- **Why:** the critique of Dec 17 (`landing/.impeccable/critique/`, 22/32) found the page reads as
  AI-built: every section is eyebrow + serif H2, a 6-card icon grid, a 01–04 steps band, a
  floating made-up dashboard, Mission/Vision cards, and an "AI insights" section bigger than
  anything built. Meanwhile the staff app has For you, People to check on, Leader activity,
  conversations, prayer & follow-up and care, none of which the page names.
- **Product truth:** `landing/PRODUCT.md` (written Dec 17) and `web/PRODUCT.md`. They say what
  can be claimed, what is next (Guests) and what is planned (AI).
- **Repos and branches:** `landing` (`feature/landing-redesign`, the page) and `web`
  (`feature/landing-redesign`, the brand guide's Marketing section only). No API or auth change.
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
   shows the four steps, step 4 holds the working waitlist form, and a real report screen sits
   beside them. The sections below follow the same order. (Chosen from three dealt structures;
   seed reference `seed:bf8664eef2a09d95`. The others were "one person's story" and "voices
   first"; parts of both are reused below.)
3. **Spanish first.** Latin American churches are the primary audience; copy is written in Spanish
   first, then English. Both complete; no `[ES TODO]` left at ship.
4. **Built, next, planned, each labelled.** Members features are shown as they exist. Guests is
   "next". AI is "planned": prayer suggestions, report summaries, suggested people to contact,
   and an MCP connector for churches' own agents. AI gets no nav link and no feature grid.
5. **Real screens only.** Every product image is a screenshot of the staff app taken from the
   local seed data (confirmed not real people), never an invented mockup.
6. **Real people, with permission.** Approved: naming Ministerio Cristiano Petra, Petra Managua
   and Petra Carretera Sur; a quote from Pastor Hamilton; testimonials from small-group leaders
   with real names and photos; photos of Luis and Petra groups. **One exists:** Francisco
   Morraz's message about the elders' follow-up (in `landing/PRODUCT.md`, used in section 3 once
   he agrees to its publication). The rest don't exist yet: the page ships without them and adds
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
   The page tells that before the elders' side. (Luis, Dec 17.)

## The page, top to bottom

**Header.** Wordmark, links *Cómo funciona* · *Para líderes* · *Para pastores* · *Nuestra
historia*, language switcher, CTA. No AI link.

**Hero (first viewport).**
- H1 kept: *"Ve lo que sucede más allá del domingo."* / *"See what's happening beyond Sunday."*
- One plain line instead of the pill badge: *En uso en Petra Managua* (the exact wording is
  Luis's call).
- One short lead naming both levels: reporting on Tuesday night reminds the leader who hasn't
  come and what they were praying for; on Wednesday the elders see where they're needed.
- The four report steps as a vertical list that doubles as the in-page outline (each links to
  its section). Step 4, *Únete a la lista*, holds the working email form (today's
  `WaitlistForm`, unchanged).
- Beside it, a phone showing the real *Nuevo reporte* step 1 screen.
- Below 768px: H1, lead, form, then the phone; the step list becomes a compact row of links.

**1 · La reunión: where this came from.** The founder story, now second on the page: Iglesia
Petra, ten years as a leader and elder, the WhatsApp/Excel/Docs reports, Acts 6. Set as a signed
first-person letter with a photo slot (Luis, or a Petra group). The headline comes from the
story's own content, not a slogan. The current Problem section's content stays, rewritten with
mercy and folded in here: in many churches reports don't get sent, follow-up slips and someone
who needed care goes unnoticed, not because leaders don't care but because they are volunteers
doing their best with their own burdens (Luis's own "we sometimes let follow-up slip" already
sets that tone). The two Problem panels go as a layout; their truth stays.

**2 · Asistencia: an assistant for each group leader.** The heart of the page. Shown on the real
screens, in the order a leader meets them while reporting:
- *Una persona a la vez* ("the meeting, church on Sunday, and a note if something needs care")
  or *Lista rápida*.
- The people who haven't been coming, shown right there.
- The prayer requests they shared before, asking for an update. This is what prompts the call:
  "¿cómo sigue tu mamá?"
- Logging care in the same moment, on noticing someone didn't come.
- Then the support around it: reminders, drafts that are never lost, answering an elder's question
  about their report, *Mi actividad* ("for encouragement, never a ranking").

Slot for leaders' testimonials with name and photo; this is where they carry most weight.
Before writing this section's copy, check each claim against the current report flow in `web`
(what is shown at report time today) so nothing planned is presented as built.

**3 · Lo que compartió el grupo: for pastors and elders.** What reaches church leadership, told
as the journey of one prayer request, one full-width band per step, each with its real screen
and a day. The leader starts it and stays in it:
1. Tuesday night: the leader adds it to the report.
2. Wednesday: it appears in *Oración y seguimiento*; copy it to the church's WhatsApp group.
3. Wednesday: *Para ti* shows the week line and *Personas para contactar*.
4. Thursday: an elder asks the leader in a conversation; the leader gets a push and an email and
   replies. Every update on a report, conversation or care log notifies the other side, which is
   what keeps follow-up moving. **Francisco Morraz's quote sits here** (with his permission): the
   elders' follow-up helped him, and conversations are more fluid and on time.
5. Thursday: the elder logs care; the person is marked as contacted.
6. Next Tuesday: filing the next report, the leader is asked for an update on that request.

The privacy line from the app, near this section: notes and conversations are seen only by
admins, elders and the group's leaders. Then *Estado de reportes* and *Actividad de líderes*,
briefly, as "how the groups are doing this week". Slot for Pastor Hamilton's quote.

**4 · Lo que viene: what's next.** Short, clearly labelled blocks:
- *Próximamente, para líderes:* a skippable "update what's pending before going ahead" step at
  the start of the report: pending prayer requests, pending care, people who haven't been
  coming. It grows from what already proved most helpful.
- *Próximamente:* the Guests product (welcome table, Sunday attendance, follow-up of first-time
  visitors).
- *Planeado:* the AI features in decision 4, plus the three trust promises kept from today's page
  (optional, people decide, never used to train models). One example card at most: today's
  suggested prayer request with Edit / Approve.

**Submit: join the list.** The closing form (second `WaitlistForm`, same component), and an honest
line about what happens next: one email when we launch; nothing else is promised until launch,
onboarding and pricing are decided.

**Footer.** Unchanged.

**Removed:** the Problem panels, the 6-card Features grid, the 01–04 How it works band, the
Philosophy section with Mission/Vision, the AI 2×2 grid and its nav link, the made-up "Group
reports" and "Weekly insights" cards. Eyebrow labels on at most two sections.

## Screens and assets

- **Screenshots** from the local staff app (`web`, port 3001) with seed data, in both languages
  (the app's language follows the user setting), at phone width for leader screens and desktop
  width for elder screens. Stored under `landing/public/screens/{es,en}/`, as WebP with width
  and height set, lazy-loaded below the fold. A short `landing/docs/SCREENS.md` says how to
  retake them when the app changes.
- **Optional, `members-api`:** nicer seed group names ("GP Bolonia" rather than "GP - #1") make
  better screenshots. Only if cheap; not required.
- **From Luis** (each one fills a slot; none blocks the release): photos of Luis and of a Petra
  group meeting; Pastor Hamilton's quote; leaders' testimonials with names and photos, with
  written permission for each (Francisco Morraz's first); confirmation of the Petra wording in
  the hero.

## Implementation order

1. **`landing`: copy first.** Spanish copy for every section, then English, in
   `messages/{es,en}.json`. Old keys removed with the sections. **Luis approves the copy before
   layout starts.**
2. **`landing`: screenshots.** Capture, crop, convert, both languages (`SCREENS.md`).
3. **`landing`: hero and header.** Step list, form in step 4, phone screen, mobile order.
4. **`landing`: sections 1 to 4 and the closing form.** One commit per section; remove the old
   section components as each replacement lands.
5. **`landing`: finish.**
   - Check 360, 390, 768, 1024 and 1440, both languages, keyboard, contrast, Lighthouse (no
     regression from today's numbers in `CLAUDE.md`).
   - Update the OG image only if the hero text changes.
   - Update `docs/DESIGN.md` and `CLAUDE.md`.
   - Rerun `/impeccable critique` and compare with 22/32.
6. **`web`: brand guide.** Update `docs/design/BRAND.md` → *Marketing* to match what shipped (it
   prescribes the pill eyebrow, floating mockup cards and alternating bands today). Tokens only
   if step 5 found a reason to change one.

## Open decisions

- Whether the step labels (*La reunión*, *Asistencia*…) appear as section labels below the hero,
  or only in the hero's outline. Decide on the first build of section 1; drop them if the
  mapping feels forced.
- The exact hero line about Petra.
- Where Matthew 9:37–38 appears, if quoted: in the founder letter beside Acts 6, or as the close
  above the final form ("pray earnestly to the Lord of the harvest to send out laborers"). One
  place only.
- Francisco's quote as sent or lightly cleaned up (no @ mention, accents), and its English
  translation, both with his OK.
- Whether the sample data in the "journey" bands uses seed names or invented, clearly-labelled
  example names (*Ejemplo*).
- Whether `docs/design/landing-page.dc.html` (the old approved design) is archived or kept as
  history.
