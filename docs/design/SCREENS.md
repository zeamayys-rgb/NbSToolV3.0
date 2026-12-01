# SCREENS.md — screen inventory

Every route in the NbS Tool. This is a **static site**: routes are `.html` files at the repo
root, and `vercel.json` sets `cleanUrls`, so `/dashboard` serves `dashboard.html`. There is no
router, no framework and no build step.

Component IDs (`CMP-nn`) are defined in [COMPONENTS.md](COMPONENTS.md).
State matrices (`SCR-nn`) are in [UI-STATES.md](UI-STATES.md).

> **Data dependency note that applies to every screen.** This is a design prototype. All
> figures — hectares, species, threat scores, benefit estimates, project records — are
> hardcoded in JS constants (`NBS_DATA`, `NBS_ANALYSIS`, `NBS_PEOPLE`, `ecosystems`). Only two
> real network calls exist in the entire codebase: the country/state/city cascade in
> `js/f08-app.js` and the Nominatim place search in `interactive-map.html`. Where a screen says
> "data dependency", read it as *what a real build would need to load*, not what loads today.

---

## Inventory

**Status** says what a screen is for today, so you can tell at a glance what to test:
`live` is part of the product flow · `reference` is a tool for the team (sitemap, design
system, taxonomy) · `redirect` only forwards old links · `archived` is kept for history in
`archive/screens/`, out of QA and out of the Vercel deploy (DEC-32). Add the row, with its
status, in the same change that adds or retires a route.

| ID | Status | Route | Name | Purpose | Primary user goal | Key components | Data dependencies |
|---|---|---|---|---|---|---|---|
| SCR-01 | live | `/` | Home | Explain the Design-to-MRV proposition to a first-time visitor | Understand what the tool does and start an analysis | CMP-01, CMP-02, CMP-03, CMP-21, CMP-22 | None (static marketing copy + images) |
| SCR-02 | live | `/login` | Log in / Sign up | Authenticate, or register a new organisation account | Get into the tool | CMP-01, CMP-02, CMP-10, CMP-11, CMP-21 | None — no auth backend exists |
| SCR-03 | live | `/interactive-map` | Interactive Map / Data Analyser | The analytical core. Draw or upload an area, then read its baseline across 5 steps | Turn a boundary on a map into a scoped NbS pathway | CMP-01, CMP-04, CMP-05, CMP-06, CMP-07, CMP-08, CMP-09, CMP-20, CMP-23 | Basemap tiles; Nominatim geocoding; boundary geometry; all five analysis layers |
| SCR-04 | live | `/new-project` | Create New Project (F05.0) | Create a project from scratch when the user already has a boundary file | Register a project without going through the map | CMP-01, CMP-02, CMP-10, CMP-12, CMP-13, CMP-23 | SHP/GeoJSON upload; ecosystem + activity catalogue |
| SCR-05 | live | `/document-generator` | Document Generator (F03) | Fill donor/standard templates (General, CCB) from project data | Produce a funder-ready document | CMP-01, CMP-02, CMP-10, CMP-14, CMP-24 | Project record; template field schema; `localStorage` (`f03_gen`, `f03_ccb`) |
| SCR-06 | live | `/dashboard` | My Project Dashboard (F04) | List and manage the user's projects | Find and open a project | CMP-01, CMP-02, CMP-15, CMP-16, CMP-17, CMP-24 | Project list for the signed-in user; `localStorage` (`nbs_deleted_project`) |
| SCR-07 | live | `/project-detail` | Project Detail (F04.1) | One project across 7 tabs: overview, collaborators, privacy, history, analysis, monitoring, MRV | Review and administer a single project | CMP-01, CMP-02, CMP-06, CMP-07, CMP-18, CMP-23, CMP-24 | Project record; collaborator list; edit history; the SCR-03 analysis result |
| SCR-08 | live | `/create-monitoring-plan` | Create Monitoring Plan (F05) | 6-step wizard turning selected activities into a monitoring plan | Produce a downloadable monitoring plan | CMP-01, CMP-02, CMP-12, CMP-13, CMP-19, CMP-24 | Selected activities (`localStorage` `nbs_selected_activities`); indicator + methodology catalogue |
| SCR-09 | live | `/monitoring-form` | Monitoring Form (F05.1.1) | Field data entry against the plan's indicators | Record this period's observations with evidence | CMP-01, CMP-02, CMP-10, CMP-19, CMP-20 | Indicator list from the plan; `localStorage` (`f0511_data`); evidence file store |
| SCR-10 | live | `/mrv` | MRV Dashboard (F06) | Show verification status and monitoring results | See whether the project is on track and verified | CMP-01, CMP-02, CMP-16, CMP-18, CMP-24 | Submitted monitoring records; verification status; indicator time series |
| SCR-11 | live | `/account-settings` | Account Settings (F08) | Manage identity, password, organisation | Change my details securely | CMP-01, CMP-02, CMP-10, CMP-11, CMP-25, CMP-26 | User profile; org record; **live** country/state/city API |
| SCR-12 | reference | `/sitemap` | Sitemap | Full page index for testers and reviewers | Reach any screen directly | CMP-01, CMP-02 | None |
| SCR-13 | reference | `/NbS_Activities_Flow_v2` | Activity Matrix Flow | Reference Sankey of ecosystem → intervention → activity → benefit → indicator | Understand the taxonomy behind the tool | CMP-02, CMP-27 | `scripts/build_activities_flow_data.py` output, inlined; **D3 + d3-sankey from CDN** |
| SCR-14 | reference | `/design-system` | Design System reference | Living catalogue of tokens and primitives | Look up a component before building | CMP-02, and every primitive | `css/tokens.css`, `css/styleguide.css` |
| SCR-15 | archived | `/archive/screens/F02-P4_Pathway_Selection` | Pathway Selection (superseded) | Original Figma rebuild of Step 4 | — | — | Superseded by SCR-03 Step 4 |
| SCR-16 | archived | `/archive/screens/F02-P5_Potential_Benefit_1` | Potential Benefit (superseded) | Original Figma rebuild of Step 5 | — | — | Superseded by SCR-03 Step 5 |
| SCR-17 | live | `/technical-docs` | The science behind it (F09) | The Help Centre's method pages, generated from the team's Reference Methodology in three groups (Methodology summary; How each phase is calculated, Phase 0 to 7; Outputs, limitations and sources) and nested under SCR-19's three science entry pages (DEC-93, updated to Reference Methodology v3 in DEC-101); every article links back to its SCR-19 section | Understand and audit how a number was produced | CMP-01, CMP-28 | Reads live parameters from `NBS_DATA`, `NBS_ANALYSIS`, `NBS_LAYER_INFO`, `ecosystems`, `indicatorMeta`, `NBS_PEOPLE` — no static copies |
| SCR-18 | redirect | `/walkthrough` | Walkthrough — **retired** | Redirect only: maps each old chapter anchor to its SCR-19 guide (DEC-30) | Keep old links working | — | None |
| SCR-19 | live | `/help` | Help Centre | The hub for everything about the tool: a landing page of entry cards, then five sections — Get started, User guide (the user manual; called *How it works* before DEC-81) (one page per stage, with the manual's screenshots), The science behind it (three entry pages over SCR-17, DEC-93), Resources, Support (FAQ, contact) | Learn the tool, find the method, or get one question answered | CMP-01, CMP-22, CMP-28, CMP-29, CMP-33, CMP-35, CMP-36, CMP-37, CMP-44 | None — static HTML plus two video files; every how-to section with a method behind it links to its SCR-17 `#docs/` article (DEC-29, DEC-30, DEC-34) |

**Orphans.** SCR-14 and SCR-17 are reachable by URL but linked from no nav, footer or
sitemap. SCR-15 and SCR-16, the Figma-rebuild sources whose content now lives in
`js/analysis-shared.js`, are archived (DEC-32).
`TODO(design): SCR-17 ships with a nav entry point on its own page only. Decide where the docs
button lives on every other screen (nav actions, footer meta, or both) and add it to CMP-01.`

---

## The shared shell

SCR-02 through SCR-14 all render the same chrome, in this order:

1. `.sitenav` (CMP-01) — logo, three links, profile dropdown, language switcher, mobile drawer.
2. `.crumbbar` (CMP-24) — breadcrumb trail. Present on SCR-05, SCR-06, SCR-07, SCR-08, SCR-10.
3. `.desktop-notice` (CMP-23) — dismissible "best viewed on desktop" note.
4. Page content.
5. `.footer` (CMP-02) — logo, the six-step Design-to-MRV flow strip, meta links, socials.

SCR-01 replaces the nav's profile block with login/signup buttons. SCR-03 drops the footer
entirely — it's a full-viewport working surface.

---

## SCR-01 · Home

**What the user is trying to accomplish.** Decide, in about ninety seconds, whether this tool
is relevant to their organisation.

**Entry** — direct link, coalition site, search. **Exit** — "Interactive Map" (SCR-03) or the
auth modal (SCR-02 in overlay form).

**Layout.** Full-bleed hero (its three headline lines each preview one key feature on hover, DEC-95, and once automatically on a first visit, DEC-105) with a scroll-driven `.stage` sequence, then five `.band`
sections: the `#journey` key-features band (three chapters, one each for the Interactive Map, the
Data Analyser and the Document Generator, DEC-94; it is also the tutorial entry point, DEC-35. Each chapter names the feature in its `h3` and two of its jobs in `h4`s; hovering an `h4` underlines it, turns it green and swaps the pinned screenshot to that job's screen (`data-shot`), restored when the pointer leaves the chapter. The full eight-phase workflow is not told here: it lives in `help.html#phases`), a dark data-flow band (the ASEAN MRV Framework drawn as an interactive flow, CMP-38, DEC-36), benefits (opens with a plain-terms strip: what the tool is, who it is for, the eleven countries and three ecosystems; then "What makes NbS matter: benefits for nature, people and climate." — its logo card names the SCeNe Coalition as the developer and carries the page's only outbound link, a text link to scenecoalition.org that opens in a new tab), one `.band-dark` `#portfolio` band holding the field stories ("Before anyone drew a boundary, we went and listened.") and then the testimony (DEC-42; seven quotes from the field visits, the V3 concept interviews and the hands-on trainings, shown as two full-bleed `.tq-row` marquees drifting in opposite directions with cards of three widths set by quote length, DEC-38, DEC-40; a person's words are never rewritten, and the field stories carry no visit dates), and the `#about` coalition
band ("Developed by": SCeNe Coalition members, then impact partners; "With support from": funders), closing on a `.finale` CTA. Each band changes tone from the one before (dark, light mint, dark, light, dark, light, dark; DEC-41, DEC-42).

Held in parity with the implemented page at `staging-fe.scenecoalition.org` (DEC-28). Hero counters are `.odo` odometer reels (the field-stories band has no figures: it tells
the field visits as narrative, and each card ends on how that site moves through scoping,
documents and the NbS Incubator); the benefit cards carry a 233px photo header; and the proof
band's portfolio is a full-viewport field-stories gallery (`.pgal`): five site tiles around the heading (the heading rises in word by word and the tiles reveal one after another; with a mouse, a tile's location shows only on hover or keyboard focus), each opening a modal with all its photos and the field note (CMP-32, DEC-98; the "coming very soon" pill was removed, DEC-42). Each feature chapter (no "STEP 0N" eyebrow and no tag row; the stage frame's HUD reads "01 / 03 · Map it", then "Measure it" and "Document it") carries
one or two "See how" links into `help.html`; the
band's header links to the demo video (`help.html#demo`) and the Help Centre. The sticky stage frame on the
left plays a short looping clip of the active feature in use (`.s-clip`, DEC-99), with the matching
Help Centre screenshot (`.s-shot`) underneath as its fallback, under a plain feature label (no
F-codes); the screenshots replaced the hand-built mock-ups.

**Components.** CMP-01, CMP-02, CMP-03 (auth modal — the same login form as SCR-02, overlaid),
CMP-21 (scroll-reveal), CMP-22 (version / "what's new" modal, fired once per visitor and
remembered under `localStorage` key `nbs-vu-seen`).

**Data.** None. Every figure is copy. This is the one screen where that's appropriate — but the
hectare, user, project and province counts read as live statistics, and since 2026-09-15 they
are a hard-coded snapshot of staging's real counters (260 users, 524,054.82 ha, 167 projects),
which makes them look more live than they are. The marquee cards carry field notes written from
the 2026 site visits (Kibongcog, Lematang, Teluk Pambang, Kampong Thom).
`TODO(design): the hero and proof bands present specific numbers as fact. Wire them to the same source staging reads, or mark them as a dated snapshot in the UI — a code comment is not enough.`
`TODO(design): the flip-card notes state field figures — 979 ha under decree, 451 ha to restore, a 2024 ordinance, "30% of what the climate needs by 2030". Confirm each against its source before the page is public; they read as verified, and DEC-11 does not cover them.`

---

## SCR-02 · Log in / Sign up

**Goal.** Get in, or register.

**Entry** — nav "Log in"/"Sign up", the SCR-01 hero CTA, or any gated action.
**Exit** — SCR-06 on success. There is no failure exit, because there is no auth.

**Layout.** Split: a brand panel carrying the value proposition on one side, the form on the
other. Two `<section class="panel">` elements, `#panelLogin` and `#panelSignup`, swapped by
toggling `.active`; `#formTitle` is rewritten to match. The same markup is reused as an
overlay modal on SCR-01.

**Components.** CMP-01, CMP-02, CMP-10 (form fields), CMP-11 (password visibility toggle),
CMP-21.

**Data.** None. Submitting navigates. No credential is validated, no session is created, no
error path exists.
`TODO(design): every authenticated screen assumes a signed-in user with no session check. Define the unauthenticated and expired-session behaviour before any backend lands.`

---

## SCR-03 · Interactive Map / Data Analyser

The most complex screen in the product — 1,604 lines of HTML pulling nine stylesheets and
three scripts, one of which (`js/analysis-shared.js`) is 1,371 lines of content.

**Goal.** Go from "somewhere on a map" to "a scoped, evidenced NbS pathway I can defend".

**Entry** — nav, SCR-01 CTA, footer flow step F01. **Exit** — SCR-04 (create a project from the
result) or SCR-07 (attach to an existing one).

**Layout.** Full-viewport map with a left analysis drawer. The drawer advances through five
steps, driven by a `data-step` attribute; `data-step="-1"` is the collapsed/reopen state, so
the map can be seen unobstructed at any point.

| Step | Heading | What happens |
|---|---|---|
| 1 | Choose your analysis area | Draw a polygon, upload a boundary, or search a place (Nominatim). Confirm via "Analyse the selected polygon?" |
| 2 | Site characterisation | Four context panes — General, Nature, People, Climate — switched by `nbsShowSitePane()`. People Context is rendered separately by `js/people-context.js` with its own SVG charts. General, Nature and Climate follow GUI 3.1 (DEC-45, DEC-46, DEC-47). **General:** Reference ecosystem, Administration and zoning status, Terrain, Landcover, Soil classification. **Nature:** Habitat area (with the area-of-habitat threshold table), Charismatic species, Conservation significance, Forest Landscape Integrity Index, Key Biodiversity Area (with a table of sites), Plant species occurrence. **Climate:** Carbon information, The annual climate ledger, Peat depth. The step title drops the word "context" on Nature and Climate and keeps it on General and People. People has no GUI 3.1 document. |
| 3 | Threat profile | Follows the GUI 3.1 "Final Data Analyzer Structure" (DEC-49). Three accordion groups, each a native `<details>` with an icon, and nothing else: **Observed Ecosystem Disturbance** (Historical deforestation, Historical burned area, Land degradation), **Ecosystem Pressure and Hazard** (Drainage canal pressure, Natural disaster risk), **Business as Usual Projection** (Deforestation risk, Fire risk). The first group starts open. There is no grouping by ecosystem: the All Ecosystem / Forest / Mangrove / Peatland views, the screening overview and the disturbance map were removed. Footer: "Review site characterisation" and "Select NbS pathways". On SCR-07 the side menu lists the three groups and opens the one chosen. |
| 4 | Design your NbS pathway | Choose ecosystem and intervention; activities render from `js/f05-shared.js`. |
| 5 | Potential Benefit | Benefit categories as flip-cards with per-tab scroll memory, `nbsInitBenefit()`. |

**Components.** CMP-01, CMP-04 (map canvas + draw tools), CMP-05 (step drawer), CMP-06
(context pane switcher), CMP-07 (People Context charts), CMP-08 (threat list), CMP-09 (benefit
flip-card), CMP-20 (the "i" info modals — two different implementations on this screen alone),
CMP-23.

**Data before the screen is useful.** Basemap tiles; a boundary geometry; then per-layer
results for all five steps. Today every value comes from the `NBS_DATA` / `NBS_ANALYSIS`
constants regardless of what polygon is drawn — the analysis output does not vary with the
input.
`TODO(design): Step 2–5 results are identical for every polygon. Testers will read this as a bug. Decide whether the prototype should label results as sample data.`
`TODO(design): the legend's **Export as Image** button (`.legend__export`, interactive-map.html:845) has no handler in any file — it is styled, it has a hover state, and clicking it does nothing. Either wire it up or remove it; an inert control on the primary screen is worse than an absent one. Found while documenting SCR-18.`

---

## SCR-04 · Create New Project (F05.0)

**Goal.** Register a project when the boundary already exists as a file, skipping the map.

**Entry** — dashboard "New project", footer flow step F02. **Exit** — SCR-06 or SCR-05.

**Layout.** Same `data-step` wizard pattern as SCR-08, plus a file drop zone: "Drop your SHP
file here to generate the Site Characterisation", with a success state ("Site Characterisation
generated") and an error region `#upErrTitle`. Steps then mirror the monitoring-plan flow —
add indicators, adjust source and frequency, assign responsible parties, notes and evidence,
review.

**Components.** CMP-01, CMP-02, CMP-10, CMP-12 (step wizard), CMP-13 (file drop zone), CMP-23.

**Data.** A parsed boundary file, the ecosystem/activity catalogue, and the indicator
catalogue. Upload is the only genuine input on the screen; nothing downstream of it varies.

---

## SCR-05 · Document Generator (F03)

**Goal.** Turn project data into a document a donor or standard body will accept.

**Entry** — profile dropdown, breadcrumb from SCR-07, footer flow step F03. **Exit** — download.

**Layout.** The HTML file is 95 lines: shell plus `<div class="f03-page" id="root">`. The entire
screen is rendered by `js/f03-app.js` (670 lines) — two template views (`gen` and `ccb`)
selected by `view`, a stepped form with per-step completion counts (`stepCounts`,
`filledCount`), a socio-economic section with live-recalculating tables (`recalcTables`), and
number inputs that format with thousand separators.

**Components.** CMP-01, CMP-02, CMP-10, CMP-14 (multi-step form engine), CMP-24.

**Data.** Template field schema; project record for prefill; `localStorage` under `f03_gen` /
`f03_ccb`. **Draft state is per-browser only** — it does not follow the user or the project.
`TODO(design): localStorage drafts are lost on browser change and silently collide between users on a shared machine. Confirm this is acceptable for the prototype and flag it in-product.`

---

## SCR-06 · My Project Dashboard (F04)

**Goal.** Find a project. Secondarily: create, delete, switch how the list is displayed.

**Entry** — post-login, nav "My Project". **Exit** — SCR-07, SCR-04.

**Layout.** `<h1>Welcome back, Adi 👋`, a profile card, then the project list in one of three
mutually exclusive regions: `#tableView`, `#gridView`, and `#emptyState`. This is the **only
screen in the product with a real empty state.** A "Create a new project" modal (`#npTitle`)
opens over it.

**Components.** CMP-01, CMP-02, CMP-15 (project table), CMP-16 (project card grid), CMP-17
(view switcher), CMP-24.

**Data.** The project list. `localStorage` key `nbs_deleted_project` carries a
delete-confirmation toast across the navigation that follows a deletion.

---

## SCR-07 · Project Detail (F04.1)

**Goal.** Everything about one project, in one place.

**Entry** — SCR-06 row/card. **Exit** — SCR-05, SCR-08, SCR-10, or back.

**Layout.** Header with the project title (`#projTitle`, truncating with ellipsis at one line),
then seven tab panels: `#p-overview`, `#p-collaborators`, `#p-privacy`, `#p-history`,
`#p-analysis`, `#p-monitoring`, `#p-mrv`. The `#p-analysis` tab re-mounts the SCR-03 Data
Analyser panes via `js/analysis-shared.js` and `js/people-context.js` — the same code, a
different container.

**Components.** CMP-01, CMP-02, CMP-06, CMP-07, CMP-18 (tab set), CMP-23, CMP-24.

**Data.** Project record, collaborators, privacy settings, edit history, the cached analysis
result, monitoring records, MRV status. Seven independent loads behind one screen — the
strongest case in the product for per-panel loading and error states, none of which exist.

---

## SCR-08 · Create Monitoring Plan (F05)

**Goal.** Turn chosen activities into a plan with indicators, sources, frequencies and owners.

**Entry** — SCR-07 monitoring tab, footer flow step F05. **Exit** — download, or SCR-09.

**Layout.** Six `data-step` sections: add monitoring indicator → review and edit indicators →
adjust data source and monitoring frequency → assign responsible parties → add notes and
evidence → download monitoring plan. The download step builds a print-ready document inline,
which is where the screen's hardcoded `'Barlow Semi Condensed', Arial` and `#042620` /
`#044c3e` literals come from — export markup that bypasses the token layer.

**Components.** CMP-01, CMP-02, CMP-12, CMP-13, CMP-19 (indicator row editor), CMP-24.

**Data.** `localStorage` key `nbs_selected_activities` (written by SCR-03 Step 4), plus the
indicator metadata table in `js/f05-shared.js` (methodology and sampling frequency per
indicator).
`TODO(design): what does this screen show if nbs_selected_activities is missing — a user who lands here directly, or clears storage between sessions?`

---

## SCR-09 · Monitoring Form (F05.1.1)

**Goal.** Record this period's field observations against the plan.

**Entry** — SCR-08, or SCR-07 monitoring tab. **Exit** — submit for verification (SCR-10).

**Layout.** 100 lines of HTML; `js/f0511-app.js` renders a sidebar of indicator groups with
per-group filled counts, indicator cards with value + evidence, a review step, and a
confirmation modal (`renderModal`, overlaid by `ov()` as `.f03-ov`).

**Components.** CMP-01, CMP-02, CMP-10, CMP-19, CMP-20.

**Data.** The plan's indicator list; `localStorage` key `f0511_data`; evidence attachments.
Evidence is rendered by `renderEvidence(id)` but has no upload target — the most
field-critical screen has the least real persistence.

---

## SCR-10 · MRV Dashboard (F06)

**Goal.** Answer "is this project verified, and on track?"

**Entry** — SCR-07 MRV tab, footer flow step F06. **Exit** — back into monitoring.

**Layout.** `.f06-hero` (eyebrow, title, meta, actions) over `.f06-grid` of `.f06-panel` cards
each with a head, title, sub and a `.chip-row`, plus a `.side-stack` column.

**Components.** CMP-01, CMP-02, CMP-16, CMP-18, CMP-24.

**Data.** Submitted monitoring records, verification status per indicator, time series for the
trend panels. Entirely static today.

---

## SCR-11 · Account Settings (F08)

**Goal.** Change my details without breaking my access.

**Entry** — profile dropdown. **Exit** — back.

**Layout.** Scroll-spy rail beside three `.card.sect` sections: `#profile` (personal identity),
`#password`, `#org` (organization info). `js/f08-app.js` (441 lines) carries the most real
behaviour in the codebase: toast, per-section save with a flash confirmation, avatar initials
synced to the name fields, password show/hide, live password strength and match checking,
forgot-password send, an email-verification OTP flow with auto-advancing boxes, paste support
and a resend countdown, and a country → province → city cascade.

**Components.** CMP-01, CMP-02, CMP-10, CMP-11, CMP-25 (OTP input), CMP-26 (cascading select).

**Data.** User profile, org record, and the **only genuine third-party dependency in the
product** — four `fetch()` calls to a countries/states/cities API, with a static fallback
(`provincesFallback`, `cityStaticFallback`) when it fails. This is the one place in the
codebase where a network failure is actually handled.

---

## SCR-12 · Sitemap

Full page index grouped as Start here / Design-to-MRV workflow / Reference / Account. Linked
from the footer only. Useful to testers; not part of the product narrative.

---

## SCR-13 · Activity Matrix Flow

A 694KB single file: a Sankey of ecosystem → intervention → activity → benefit → indicator,
generated by `scripts/build_activities_flow_data.py` and inlined. **Loads D3 and d3-sankey from
a CDN and guards for their absence** (`if (typeof d3 === 'undefined' || !d3.sankey)` → writes
into `#err`) — the only explicit dependency-failure state in the product. Also the only file
besides `js/version-modal.js` that reads `prefers-reduced-motion` and acts on it.

**Embed mode.** `?embed` hides the title block, the filter toolbar, the stat strip and the
footer, leaving the legend and the diagram. SCR-17 §7.5 iframes the page that way as a figure
above the seventeen-row table; the filters are dropped there because the embed is an overview
and its CTA sends anyone who wants to interrogate the matrix to this page. See DEC-26.

**Breadcrumb.** `.crumbbar` (the same bar as F04.1) replaces the old eyebrow: Home › Help Centre ›
Activity matrix, with the middle crumb pointing at Phase 4b of the user guide. Every matrix link inside a
Methodology article gets `?from=methods` from `docs-shell.js`, which swaps the middle crumb to Methodology (Phase 4a · Decision
matrix). Hidden in embed mode.

---

## SCR-14 · Design System

Living catalogue rendered from `css/styleguide.css` against `css/tokens.css`. Linked from
nothing. It is the closest thing to design documentation that exists in the product, and it is
unreachable by a user.
`TODO(design): link SCR-14 from the sitemap, or accept it as a developer-only URL and say so in the README.`

---

## SCR-17 · Technical Documentation (F09)

> **Rebuilt 2026-11-23 (DEC-93).** The 24 articles described below were replaced by 18 that follow
> the team's *NbS Tool v3 · Reference Methodology*. Group 1, Methodology summary: `summary`,
> `requirements`, `scope`, `workflow`, `landcover`. Group 2, How each phase is calculated: `phase1`,
> `phase2`, `phase3`, `phase4a`, `phase4b`, `phase5`, `phase6`, `phase7`. Group 3, Outputs,
> limitations and sources: `outputs`, `troubleshooting`, `worked-example`, `limitations`, `sources`.
> Retired ids forward through `moved` in `js/docs-index.js`. Where the text below names an older
> article (the annex pages, the split Phase 4a and Phase 5 pages, Parameters and glossary), read
> it as history.
>
> **Updated 2026-11-27 (DEC-101).** Now follows *Reference Methodology v3*. One article added:
> `phase0` (Interactive Map), first in group 2. `sources` is titled *References*. 19 articles.

**What the user is trying to accomplish.** Find out how a figure they are looking at was
produced, and what it is safe to claim from it — before it goes into a proposal.

**Entry** — the `.nav-doc-button` in the nav actions, or a `#docs/<article-id>` deep link.
**Exit** — back to any nav destination. There is no forward step; this is a reference surface.

**Renamed Methodology (DEC-30).** Nav label, page title, sidebar head and breadcrumb read
*Methodology*; the URL and the `#docs/<id>` hashes are unchanged. The sidebar opens with the
Help | Methodology switch (CMP-34). Every article whose phase has a Help guide ends with a
*Do this in the tool* callout built from `HELP_GUIDES` in `js/technical-docs.js`; that table is
the mirror of the *How it's calculated* boxes in SCR-19 and the two change together. Sidebar
labels carry no source-document codes: "Phase 4a" is "Phase 4", the "Annex A · Layers" group is
"Data layers". Section numbers (§) stay in citations, where they trace a figure to its source.
A `?q=` parameter pre-fills the search; an empty search offers the same query on SCR-19.

**Shared shell, and two articles moved out (DEC-31).** The sidebar, search, "On this page"
list, pager and hash routing are now `js/docs-shell.js` (CMP-35), the same engine SCR-19 runs;
`js/technical-docs.js` only supplies the articles (`docsArticleHtml`) and the live parameters.
The article list moved from `TECH_DOCS.articles` to `js/docs-index.js`. Search covers both
pages: matches here first, then *Also in Help*. *Introduction & the SCeNe Coalition* and *How
the NbS Tool works* moved to SCR-19 (*Who is behind the NbS Tool*, *What the NbS Tool is*, *How
the NbS Tool works*); old `#docs/introduction` and `#docs/how-it-works` links forward there via
the index's `moved` map. *About this documentation* (source document, date, status) stays and
closes *Parameters, formulas & glossary*. The page opens on *Region, ecosystems & pathways*.
**Twenty-one articles in six groups** now; the paragraph below describes the earlier count.
**Twenty-three since DEC-43:** *Phase 6 · Monitoring Plan* and *Phase 7 · Generated documents*
follow *Climate benefits & carbon*. They are the only articles not transcribed from the
methodology document: Phase 6 reads `indicatorMeta` live, and Phase 7 describes the F03
templates in prose.

**Layout.** Three-column reading grid, `230px / minmax(0,900px) / 180px`, gap 44px, sidebar and
TOC both sticky. Below 1100px the TOC is dropped; below 820px the sidebar collapses to a
horizontal chip rail above the article. `body.docs-active` hides the analyser toolbar, topbar
and footer so the layout owns the viewport.

**Content model.** One `TECH_DOCS.articles` array drives three things at once: the grouped
sidebar, the search index (`label + keywords + group`), and the previous/next order.
**Twenty-four articles in seven groups**, mirroring the section order of the Coalition's
*Data & methodology documentation* so the two can be read side by side — Start here, Scope,
The five phases, Benefit detail, Annex A · Layers, Checks & limits, Reference. Each article is
a function returning `docHero(...)` plus a sequence of `docSection(...)`, and each `<h2>`
inside a `.doc-section` becomes a TOC anchor, tracked by an IntersectionObserver at
`rootMargin: '-22% 0px -68% 0px'`.

The six Annex A articles — one per annex section, A.1 to A.6 — carry thirty-four layer records
built by `docLayer(name, indicator, fields)`, which renders one `.doc-details` per layer with
the source document's own field order (why it matters, citation, attributes, sources,
pre-processing, method, QA/QC, where it appears, disclaimer). A field the source leaves blank is
not printed rather than filled in. Each annex article is split into two to four thematic
`docSection`s so the TOC rail stays useful on a page of collapsed records.

Method tables carry a `docSource('Table n')` citation line (`.doc-source`) naming the table
they were transcribed from.

One article embeds another screen. *Phase 4a · Decision matrix* opens §7.5 with a
`.doc-embed` figure that iframes **SCR-13** at `?embed`, followed by a `.doc-cta` link to the
full page. The figure shows where the seventeen rows lead once a pathway is assigned; its
caption states the limit, which is that the six rows resolving to *Carbon ineligible* carry no
activities and so do not appear in it. See DEC-26.

**Addendum (DEC-34).** SCR-17 is now the method half of the Help Centre. The CMP-34 switch is
gone; the sidebar head reads *Help Centre* and the sidebar is the same tree SCR-19 shows, with
this article's parent (one of the four *science behind it* entry pages) expanded. Each article's
kicker names that parent (*How each phase is calculated · Phase 3*). The search box searches
both pages and lists every match flat. The page title is *The science behind it*. Every *Do this
in the tool* box still links to a SCR-19 section (`HELP_GUIDES`), now by section id inside the
*User guide* pages (`#phase-3`, `#phase-4b`, `#faq-accounts`, `#carbon`, `#sources`, `#not-do`, `#cite`).

**Data dependencies — the point of the screen.** No figure on SCR-17 is typed into prose.
`readLiveParameters()` reads the same objects the product renders from, including parsing the
Data Analyser's own rendered benefit HTML for its methods, metrics, formulas and carbon
deduction chain. A value that cannot be read prints a visible `TODO` rather than a plausible
constant. See DEC-21.

One kind of content is transcribed rather than read, and it says so on the page.
Every **method** statement — constants, rates, class tables, decision rows, formulas,
citations and publisher disclaimers — is transcribed from the methodology documentation and
cites its section number (DEC-24). Site figures stay live. The two are kept visibly apart:
a method constant cites a `§`, a site figure cites a source object.

**States.** See [UI-STATES.md](UI-STATES.md) — SCR-17 has no loading or failure state (all data
is synchronous and in-page), but it does have a *missing parameter* state, rendered inline as
`.doc-todo`, and an *empty search* state (`.docs-nav-empty`).

**Accessibility.** The article region is `tabindex="-1"` and focused on article change so
keyboard and screen-reader users land on the new content; nav buttons carry `aria-current`;
TOC links move focus to their target section; the skip link targets `#docs-article`.

---

## SCR-18 · Walkthrough

> **Retired 2026-10-13 (DEC-30).** Every screenshot and explanation below moved into SCR-19's
> phase guides. `walkthrough.html` is now a redirect that maps each old chapter anchor to the
> matching guide (`#area` → `help.html#phase-1`, and so on). The record below is kept as history.

**What the user is trying to accomplish.** Learn what the tool can do, and what each control on
each screen is for, without having an account, a boundary file, or anyone to demo it to them.

**Entry** — the footer's "NbS Tool Tutorial" link, present on every screen carrying the footer
(thirteen files), and the Start-here group of SCR-12. **Exit** — any route chip in the body, or
the closing CTA to SCR-03. There is no forward step; this is a reference surface.

**Layout.** Two-column reading grid, `250px / minmax(0,1fr)`, inside `.docs-layout` from
SCR-17's stylesheet. The right-hand TOC that SCR-17 carries is dropped: SCR-18 is one
continuous document, so its sidebar already *is* the full table of contents and a second one
would list the same anchors twice. The reading column takes the width the third column gives
up, because a screenshot of a 1440px screen reads better wide. Below 1100px the sidebar
narrows; below 820px it becomes the horizontal chip rail SCR-17 already defines. The footer is
**not** hidden — `body.docs-active` is never set, because the footer is this screen's own entry
point.

**Content model.** Static HTML. Eight `<section class="wt-chapter">` blocks, each with a
chapter number, an `<h2>`, and a lead paragraph, following the product's own workflow order
rather than the F-code order:

| # | Chapter | Covers |
|---|---|---|
| 1 | Start here | SCR-01, the shared shell (CMP-01, CMP-02), SCR-02, SCR-11 |
| 2 | Step 1 · Scope | SCR-03 step 1 — layer rail, legend, search, draw, upload, confirm |
| 3 | Step 2 · Analyse | SCR-03 steps 2–5, including CMP-20 provenance modals |
| 4 | Step 3 · Manage | SCR-06, SCR-07 (all seven tabs) |
| 5 | Step 4 · Plan | SCR-04, SCR-08 |
| 6 | Step 5 · Document | SCR-05, both templates |
| 7 | Step 6 · Monitor | SCR-09, SCR-10 |
| 8 | Reference | SCR-17, SCR-13, SCR-12, CMP-22 |

**Forty-eight screenshots** (CMP-29), committed under `assets/walkthrough/`, captured at
1440×884 CSS px on a 2× display and stored as WebP. Every one carries `width`/`height`
attributes so its box is reserved before it loads — without them, forty-eight lazy images
produce cumulative layout shift that breaks the scroll-spy. See DEC-27.

**Data dependencies.** None. The page is static, which is the point: it must still describe the
tool when the tool is down, and it must not imply live figures. The sample-data warning is the
first thing under the hero, because the screenshots are full of numbers that are not
measurements (DEC-11).

**Behaviour.** One script, `js/docs-spy.js`, shared with SCR-19: a sidebar scroll-spy. It is position-based rather than an
IntersectionObserver — the question is "which heading did I last pass", and an observer only
reports *changes* in intersection, so at the top of the page and anywhere between two headings
no element is intersecting and an observer leaves a stale highlight behind. Reading positions
on a `requestAnimationFrame`-throttled scroll always gives the right answer. Below 820px the
same function scrolls the current chip into view in the horizontal rail.

**States.** See [UI-STATES.md](UI-STATES.md). SCR-18 has no data-driven state: it cannot be
empty, partial, stale or failed. Its only degraded state is a screenshot that fails to load.

**Accessibility.** The sidebar is real anchors to real ids, so navigation works with JavaScript
off; the spy only moves a highlight. Heading levels nest properly — `h1` hero, `h2` chapter,
`h3` numbered sub-feature, `h4` a tab or lettered route within one — with no skipped level.
Every screenshot has descriptive alt text naming the controls visible in it, not a restatement
of the caption. Decorative chevrons are `aria-hidden`. The skip link targets `#wt-article`.

`TODO(design): the screenshots will drift as the UI changes. Decide whether they are
regenerated per release or per PR that changes a captured screen, and record it here.`

---

## SCR-19 · Help Centre

**What the user is trying to accomplish.** Find out what the tool is, learn how to run it,
check how a number was produced, find the Coalition's documents, or get one question answered —
*is it free, what file do I upload, can I put this number in a proposal, who can see my project.*

**Model.** A help centre in the shape of Global Nature Watch's: a landing page whose only job
is to direct, then sections of pages. The content comes from four team documents in
`docs/reference/GUI3.1/Help Page/` (November 2026): the NbS Tool v3.0 User Manual (the *User
guide* section), the Reference Methodology (SCR-17, *The science behind it*), the FAQ and the
Glossary (both under *Support*), reworded into plain English. Where those documents disagree
with each other or with the GUI v3.1 screens, the screens win and the disagreement is a
`TODO(design)` below (DEC-81). The Coalition page is the only one not in the manual; it keeps the text from the
previous Help Centre, which came from the methodology document.

**Entry** — the "?" Help icon at the right end of the site navigation (CMP-01, DEC-39; previously the *Help Centre* link item, which replaced *Methodology*), the
footer's *Help Centre* and *Contact Us* links, the home page's *See how* links, every *Do this in
the tool* box on SCR-17, old walkthrough links via the SCR-18 redirect, and retired article ids
via the `moved` map. **Exit** — route chips to the product screens, *The science behind it* boxes
and the science entry cards into SCR-17, the external resource cards (once they have addresses),
and `mailto:` links to support.

**Layout — the same shell as SCR-17 (DEC-31).** The three-column reading grid from
`css/technical-docs.css`: sidebar (head, search, the Help Centre tree), one article, "On this
page". Below 1100px the TOC drops; below 820px the sidebar becomes the chip rail, with children
flattened into it. The site footer stays. `css/help.css` adds the landing actions, entry cards,
the eight-phase chart, the demo video, route chips, key points, numbered steps, screenshot
figures and contact cards.

**Content model.** Static HTML: twenty-three `<div data-doc="id">` articles inside `#docs-article`,
each a `.doc-hero` and one or more `.doc-section`s whose `h2`s feed the TOC. Their ids, groups,
labels and search keywords are rows in `js/docs-index.js`. `DocsShell.mount({ page: 'help' })`
lifts the articles out of the flow and shows one at a time, routed by `#id`; a hash that names a
section inside an article opens that article scrolled to it (`#phase-2`, `#carbon`).

| Section | Pages (id) |
|---|---|
| — | Help Centre landing (`home`): hero, *Open the NbS Tool* / *Watch the video tutorials*, then one group per section. *Video tutorials* (`home-videos`) carries the overview video slot; *User guide* (`home-how`) carries the phase table: one row per phase with its guide link and its method link |
| Get started | What the NbS Tool is (`what-is`) · Video tutorials (`demo`: sections `demo-watch`, the 49-second demo, and `videos`, the YouTube tutorials) · Who is behind the NbS Tool (`who`) |
| User guide | The eight phases (`phases`: the chart, calculated / reported / described, where the tool fits) · Run an analysis (`analysis`: an entry page of phase cards, like the science entry pages) with eight pages nested under it in the sidebar: `phase-0` to `phase-5` (their sub-headings are sections: `phase-2-general`, `phase-2-nature`, `phase-2-people`, `phase-2-climate`, `phase-4a`, `phase-4b`, `phase-4-duration`), `monitoring` (Phase 6) and `documents` (Phase 7) · Manage your project (`manage`: sections `projects`, `project-inside`, `project-import`, `record`, `record-progress`, `record-own-data`) |
| The science behind it | What the tool analyses (`science-scope`) · How each phase is calculated (`science-method`) · The data behind each figure (`science-data`: sections `reports`, `sources`) · Limits, carbon and how to cite (`science-limits`: sections `not-do`, `carbon`, `cite`). Each is an entry page: a short lead, then cards to its SCR-17 articles, which the sidebar nests beneath it |
| Resources | Guidebook, technical note, MRV framework and manual (`resources`): four external-document download rows |
| Support | Frequently asked questions (`faq`: sections `faq-results`, `faq-accounts`, `faq-using`, `faq-trouble`) · Glossary (`glossary`: sections `glossary-core`, `glossary-general`, `glossary-nature`, `glossary-climate`, `glossary-threat`) · Contact us (`contact`) |

**One phase numbering (DEC-81).** Phases 0 to 7 as the chart draws them, with Phase 4 in two
parts: 4a the pathway, 4b the activities. The landing page's table, the chart, the guide's
headings, the FAQ's "main steps" answer, the sidebar labels in `js/docs-index.js` and the hero
kickers of SCR-17 all use these numbers and names. A phase must never be numbered or named
differently in one of them.

The page order inside *User guide* follows the manual's phase order (6, 7, then after the
analysis), not the order the brief listed them in; the chart on *The eight phases* would
otherwise contradict the sidebar.

**Screenshots (CMP-29).** The manual's 41 captures, in `assets/help/`, 1600px wide, named by
what they show (`select-confirm.jpg`, `mrv-dashboard.jpg`). Four of them (`site-general`,
`site-nature`, `site-climate`, `threat-profile`) were recaptured from this build in November
2026, because the manual's showed the v3.0 layout of Phases 2 and 3. The nine PNG originals were
re-encoded as JPEG. The previous `assets/walkthrough/` captures are deleted. The manual's figure
of the old methodology page is not used: it shows the sidebar this change replaced.

**Demo (CMP-37).** `assets/help/demo-loop.mp4` (12 s, 1280×720, silent) loops as the cover;
`demo-full.mp4` (48.5 s, 1080p, no audio track) plays on request. Together 7.9 MB, served
statically.

**Video tutorials (CMP-42).** YouTube videos or self-hosted `.mp4` files (DEC-104), one slot per stage, whose addresses are the
`HC_VIDEOS` map in the inline script of `help.html`. Slots sit on the landing page (overview),
on *Video tutorials* (all five) and under the hero of each guide page (hidden until its video
has an address).

**Cross-links to SCR-17.** Every *User guide* section with a method behind it closes with a
*The science behind it* box, and the sub-sections of Phases 2, 4 and 5 carry their own link to
the matching method section (`technical-docs.html#docs/<article>/<section>`); SCR-17's
`HELP_GUIDES` is the mirror, keyed by section id.

**Behaviour.** All of it is CMP-35, plus the inline demo and video-tutorial script in `help.html`.

**Data dependencies.** None. The only numbers are the two hectare allowances, the duration
range, the privacy levels, the demo length and the version — product facts, not analysis
results.

**Accessibility.** With scripting off every article renders in sequence as one page, with
working in-page anchors. The sidebar is links; the current page carries `aria-current`. Headings
nest `h1` article, `h2` section, `h3` sub-heading. The FAQ uses native `<details>`. Every
screenshot has descriptive alt text. The looping video is `muted`, has an `aria-label`, and does
not autoplay under `prefers-reduced-motion`; the full demo plays with native controls. The
external resource cards are not links until they have addresses, and say so.

`TODO(design): the four Resources rows (guidebook, technical note, MRV framework, user manual)
need published addresses from the Coalition. Rendered as non-links with a "Link coming soon"
pill until then.`
`TODO(design): the privacy notice and terms of use are rendered as one plain sentence under
Contact us. They need legal text from WRI before launch.`
`TODO(design): the member table lists ZSL and not IDH; the home page partner strip shows IDH.
Confirm with the Coalition.`
The guest area allowance is 100,000 ha and the signed-in allowance 500,000 ha, everywhere: the
User Manual, SCR-03, this page and SCR-17 (DEC-102).
`TODO(design): the video tutorials have no addresses yet; every slot reads "Video coming soon".`
`TODO(design): the Glossary source document is a draft due for review (25 November 2026).`
`TODO(design): the Reference Methodology says the project duration is set in Phase 1; the
screens and the User Manual set it in Phase 4. The Help Centre follows the screens.`
