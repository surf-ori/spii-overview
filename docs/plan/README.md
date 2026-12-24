# Plan: two routes, two assessments (December 2026)

From the feedback session with Jason and Maurits on 15 December 2026. This page says what we change,
in which repository, in what order, and how far we are. It is updated as each step lands.

**Status:** ☐ to do · ◐ in progress · ☑ done (merged and checked live) · ⚑ needs a decision

## What went wrong

Two things got mixed up while building the journey between the tools:

1. **1B seemed to have lost POSI+SPII.** It had not: 1B's default is POSI v2.0 with the three
   complementary SPII principles (23 principles), the framework the working group chose on 1 October
   2026. (The draft "POSI+SPII merged v0.5" was taken out on purpose after Nida's feedback of
   10 November and stays out.) What people saw was point 2.
2. **The interoperability form ended up in 1B.** 3B linked each report to 1B together with the
   interoperability framework, so 1B opened on interoperability instead of on the principles. The
   interoperability assessment belongs in 3B.

## Where we want to be

One entry with two routes:

```
                      Who are you?
          ┌───────────────┴────────────────┐
     Researcher                  Infrastructure provider
          │                                 │
  Service catalogue          1. Describe your infrastructure        (2B)  Make it visible in EOSC
  wheel · cards · filters    2. Align it to POSI+SPII               (1B)  Make it governed and sustainable
  views: normal ·            3. Assess its interoperability         (3B)  Make it frictionless
  principles · interop
```

Each tool does one thing:

| Tool | For | Does | Backend |
|---|---|---|---|
| **2B** Service catalogue | researcher | find services: the wheel in three views (normal, principles alignment, interoperability), cards, filters | catalogue API (with PID minting) |
| **2B** Service description | provider | describe a service, place it on the landscape, download the files for `/.well-known/` | same catalogue API |
| **1B** Principles alignment | provider | assess the service against POSI+SPII, download the Word report | none (browser only) |
| **3B** Interoperability assessment | provider | assess the service against the interoperability guidelines, with automatic checks that fill in the answers | checks API |

## A. Two separate assessments

| # | Step | Repository | Status |
|---|---|---|---|
| A1.1 | 1B opens on POSI+SPII (POSI v2.0 with the complementary SPII principles), also from the journey's "Align" step | 1B | ☑ |
| A1.2 | 1B no longer takes the interoperability framework (a link with it gets a message pointing to 3B); 3B and the catalogue no longer send it | 1B, 3B, catalogue | ☑ |
| A1.3 | Answers already given in 1B on interoperability stay saved and are taken over by 3B's form (nothing is lost) | 1B, 3B | ☑ |
| A2.1 | The interoperability assessment form in 3B: an answer and a note per recommendation, grouped Part B (research objects) and Part C (the service) with their GORC elements, saved as you go, in the joint summary (Word, PDF, Markdown, JSON) and back on import | 3B, design system | ☑ |
| A2.2 | **Run the checks and fill in the answers** (in the browser) and **Fill in the answers from this report**; a person's own answer is never overwritten. Through the checks API (F1) for what a browser may not read: the app asks it first and falls back to the browser; **waits for the API to be hosted** | 3B, 1B | ◐ |
| A2.3 | For each recommendation, **What to do**: the concrete steps from the guidelines (`improvementAction` in `spii-interop-v0.4.json`), shown in the form | 3A, 3B | ☑ |
| A3 | From the service description form, **the files for the provider's server**: `/.well-known/api-catalog` (RFC 9727 Link Set), the service description it points to, `/.well-known/security.txt`, the `<link>` lines for the home page and the server settings (content type, CORS). The form takes the interfaces (API, OpenAPI description, documentation), MCP server and data contracts. The SPII 3B check finds G1.1, G1.2, G1.4, G1.7 and G1.8 valid on the generated files | catalogue | ☑ |

## B. One entry, two routes

| # | Step | Repository | Status |
|---|---|---|---|
| B1 | The starting point: a **Start here** card on the overview page (near the top, with the catalogue's wheel): *Find services* (researchers, the 2B catalogue) and *I provide an infrastructure* (the providers' route), and a pointer straight to 1B for those who come for the principles alignment. The 2B catalogue says who it is for and links the route | overview, 2B | ☑ |
| B2 | The providers' route (`2B/providers/`): the three cards (Describe · Align · Assess), each with a GORC mini-card that lights its elements; with an infrastructure on its way, the cards link to it and show what is done | 2B, design system | ☑ |
| B3 | The wheel switches between *Services*, *Principles alignment* and *Interoperability*: in a level view each stage gets a badge per level (high 75% or more, medium 50–74%, low under 50%, not assessed), with icon, colour and a legend | catalogue | ☑ |
| B4 | Filters on principles alignment level and on interoperability level; the cards then show the level | catalogue | ☑ |
| B5 | Where the levels come from: principles from `catalogue.principles` in the service record (only the score of a 1B alignment, taken from 1B in the same browser or from an imported joint summary in the description form, reviewed like any change); interoperability from 3B's weekly index (share of automatic checks found valid) | catalogue, 1B, 3B | ☑ |
| B6 | The GORC mapping below, in the design system's `spii-deliverables.json` (the overview page's cards and matrix, 1A included, and the route's mini-cards follow it). The 2A taxonomy already labels tool classes with their GORC perspective (researcher-facing tools and services, or enabling ICT), which matches | design system, overview, 2A | ☑ |

GORC elements per route (from the feedback):

| Route | Primary GORC elements | Also |
|---|---|---|
| 1 Describe (2A landscape, 2B) | Services & tools · ICT infrastructure (compute, storage, AAI) · Research objects | |
| 2 Align (1A principles, 1B) | Governance · Engagement (researcher-centric) · Human capacity · Rules of participation · Sustainability | |
| 3 Assess (3A guidelines, 3B) | Interoperability · Standards & conventions | Research objects (Part B) · Services & tools and ICT infrastructure (Part C) |

## C. The interoperability guidelines

| # | Step | Repository | Status |
|---|---|---|---|
| C1 | **Part B = research objects** (interoperability and standards of what a service holds: publications, data, software) and **Part C = the service** (interoperability of the tool itself). Each part opens with its GORC tiles highlighted: Part B research objects + standards/interoperability; Part C services & tools + standards/interoperability (and ICT for access) | 3A, 3B | ☑ |
| C2 | **What to do** for each guideline: "as an infrastructure provider, concretely: …" (steps, the easiest route, an example file). The same text feeds A2.3 | 3A | ☑ |
| C3 | Take over the changes in Maurits's version of 15 December (see the comparison below) | 3A | ☑ |
| C4 | Keep the addition that the EOSC Federation resource catalogue guidelines (the OpenAIRE Guidelines) lead for literature, data and software: **already in Maurits's version and in ours (F3); kept** | 3A | ☑ |
| C5 | A data contract (G3) is about the **research object**: its ODCS YAML file states at least the FAIR elements of Part B (a table per element, and an example that validates against ODCS v3.2.0) | 3A | ☑ |

### Comparison: Maurits's version (15 Dec) with the one before (22 Nov) and our draft 0.3

| Topic | Maurits 15 Dec (changed from 22 Nov) | Our draft 0.3 | Action |
|---|---|---|---|
| Scope | Bulk metadata exchange as **Apache Parquet** is now in scope (under A1); Iceberg, updates, deletions and snapshots come later | Parquet and Iceberg out of scope (§1.4) | take over |
| F3 exchange format | Store internally in whatever format suits; exchange as: data DCAT, software CodeMeta (+ schema.org), publications per the OpenAIRE Guidelines (Literature v4 `oai_openaire`, required for EEN registration; CRIS v1.2 CERIF-XML; Data Archives next to DCAT); DataCite or Crossref for registering the DOI itself; SKG-IF for knowledge graphs (TF-2026); the OpenAIRE profiles are XML via OAI-PMH, next to JSON-LD | OpenAIRE Guidelines present; no SKG-IF, no Crossref, no XML/JSON-LD note | add the missing parts |
| A1 retrieval | Structured as a **CDIF basis** (JSON-LD in or linked from the landing page; sitemap; FAIR Signposting) plus other routes: OAI-PMH (required by OpenAIRE and EEN, XML only), OpenAPI/SPARQL, COAR Notify, FAIRiCat, bulk download as Parquet | a list of routes | restructure |
| F1, F2, IR1–IR4 | essentially unchanged | — | none |
| "Under discussion" | the note on cursive/yellow text is gone (fewer italic passages: 103 → 76) | still has "(under discussion)" markers | check each with Maurits; remove where settled |
| Sources | adds the OpenAIRE Guidelines, SKG-IF, Apache Parquet and the EEN registration guideline | partly | add |

How this was compared: the text of both Word files was extracted and diffed paragraph by paragraph and
table by table (python-docx), then checked against `guidelines/draft.md` in the 3A repository.

## D. Taxonomy

| # | Step | Repository | Status |
|---|---|---|---|
| D1 | The Sankey (alluvial) diagram in the 2A explorer starts with the three research phases **before · during · after** (the taxonomy's existing grouping of the stages), then the lifecycles | 2A | ☑ |

## E. PIDs for services

| # | Step | Repository | Status |
|---|---|---|---|
| E1 | A PID field in the service description (Handle or DOI, also pasted as a link), stored as `service.alternativeIdentifiers` in the EOSC model, shown on the card's detail as a link to its resolver and in the description file | catalogue | ☑ |
| E2 | **Minting with SURF's PID service** (Handle, ePIC), with a metadata record after PIDINST read for services. A PID is permanent, so only after review: the provider ticks *Ask for one* (shown when the API mints), a maintainer runs the workflow *Mint PIDs*, which proposes the Handles in a pull request; the API endpoint needs the operators' token. Built and tested against a fake Handle server; **waiting for a SURF prefix and credentials** to test against the real service | catalogue | ◐ |

## F. Architecture and deployment

**Question:** do we still split the tools over three repositories, with separate UI and backends?

**Proposal: yes, three tool repositories, and no further split.** Each repository holds one tool, its UI
(static files) and, where it has one, its backend in its own folder and its own container. A separate
repository per backend would mean versions that must move in lockstep, for no gain at this size.

**Decided 16 Dec: one UI for providers, on the principles UI (1B) as its base.** One code base for the
app; the catalogue stays a component of its own repository (embedded); the 1B, 2B and 3B addresses stay
as entrances; the backends stay separate.

| Repository | UI | Backend |
|---|---|---|
| `eosc-services-catalog` | the catalogue component (`app/`): in the SURF jacket, the SPII 2B jacket, and embedded in the one app (`window.CATALOGUE.embed`) | catalogue API (`api/`, FastAPI): catalogue, scrape, PID minting; the weekly walk |
| `spii-1b-principles-alignment-tool` | **the one app**: Overview = the catalogue; + Add infrastructure = the providers' three steps; per infrastructure Describe (the catalogue's form), Principles, Interoperability (3B's guidelines and checks) | — |
| `spii-3b-toolbox-shared-tools` | the one app in its 3B jacket (opens on Interoperability); the weekly checks page (`checks/`); the guidelines as a framework file; `checker.js` | checks API (new: a small FastAPI wrapper around `spii_check`, for the checks a browser cannot do) |
| `spii-2b-infrastructure-mapping` | the catalogue in the SPII jacket, for researchers; its provider links open the one app | — (uses the catalogue API) |
| `spii-design-system` | shared look, journey bar, export/import | — |
| `spii-3a-…`, `spii-2a-…`, `spii-1a-…` | guidelines, taxonomy, principles (content) | — |

| # | Step | Repository | Status |
|---|---|---|---|
| F0 | **One UI** (decided 16 Dec): the 1B app with the catalogue as its Overview, "+ Add infrastructure" with the providers' three steps, tabs only for the infrastructures opened there, and per infrastructure the steps Describe, Principles and Interoperability (the framework follows the step) | catalogue, 1B, 3B, 2B, overview | ☑ |
| F1 | The checks API: `POST /api/check {address, service}` returns the same report as the weekly check; same safety rules (public addresses only), with time, request, parallel and per-client limits; the app asks it first. Built, tested and checked end to end in a local container; **not hosted yet** (see the deployment guide) | 3B, 1B | ◐ |
| F2 | A `Dockerfile` for each backend (built and tested in their workflows) and one [`deploy/compose.yaml`](../../deploy/compose.yaml) that runs both behind one address; built from `main` and checked locally | catalogue, 3B, overview | ☑ |
| F3 | **Deployment guide for Ivar's team**: [`docs/deploy/`](../deploy/README.md): what runs where, the two containers, settings (allowed origins, PID account), security (the egress rule), updating, checking a deployment, the decisions left | overview | ☑ |

## G. The principles self-assessment: feedback round of 16 December

Source: *Feedback Tool December 2026* (user feedback on the assessment tool, 16 Dec). The tool is a
**reflective self-assessment**, not a score: less quantification, fewer options by default, and a page that
explains itself. "Simple mode" is the default; "expert mode" (a toggle in Settings) shows what only some need.

**Status (17 Dec):** G1–G20 are merged and checked live (1B: 390 checks; 3B, 2B and the catalogue's tests pass; in the browser on the live sites: the landing in 1B, 3B and 2B, the introduction and its link, simple and expert mode, the reflection, the scale switch, the progress, the folded summaries, × on a tab, the Overview's detail with *Edit a copy*, the name while typing; no horizontal scroll at phone width). Not checked: the link to the POSI adopters' page, as this session's network does not allow that host. G21 was taken on in full on 17 December, together with section H below.

| # | Step | Repository | Status |
|---|---|---|---|
| G1 | **Name:** "Principles Alignment Self-Assessment Tool" (title, bar, README) | 1B | ☑ |
| G2 | **Landing:** the 1B address opens the assessment itself (the Principles step of *Your infrastructure*), not the Overview; 3B's address its Interoperability step; `#overview` stays the catalogue | 1B | ☑ |
| G3 | **"Your infrastructure"** instead of "Unnamed infrastructure" (tab, step bar, dialogs) | 1B | ☑ |
| G4 | **Introduction to POSI** at the top of the Principles step, before the name: the four paragraphs of the feedback, verbatim, with the link to [POSI Adopters](https://openscholarlyinfrastructure.org/adopters/) | 1B | ☑ |
| G5 | **Saving:** the work is saved automatically in this browser as you type (as before); a visible "Saved in this browser" next to the progress, and a **Save** button left of *Next step* with the Export menu | 1B | ☑ |
| G6 | **Research activities:** title "Which research activities does your infrastructure support?"; no "Map it on …", no MaLDReTH or "SPII addition" headers: one row of buttons, *Assessment* among them; hover shows only the definition; MaLDReTH credited in the (i) | 1B | ☑ |
| G7 | **Less quantification:** "Alignment summary" and "Alignment per principle" move below *Next step*, folded by default; the summary is a stacked bar per section with the number of answers per level, N/A and not answered (only with a scale); no percentages on the assessment page | 1B | ☑ |
| G8 | **Per principle:** the reflection box right under the levels, **required**, with the instruction text of the feedback and room to write; *Ideas to improve* and *Examples* under it | 1B | ☑ |
| G9 | **No generated questions** under the principles' titles (they are not POSI's) | 1B | ☑ |
| G10 | **No stars** (what matters goes into the reflection) | 1B | ☑ |
| G11 | **No OpenAIRE/OpenAlex/HAL examples** to load (they show percentages); the introduction points to the POSI adopters' reports | 1B | ☑ |
| G12 | **Simple and expert mode** (Settings; simple by default). Simple: no Import, no Customise frameworks in the bar; Export only *Save to Word* and *Send to share*; no *+ Add assessment*; the frameworks dialog shows the catalogue only | 1B | ☑ |
| G13 | **No tour button** (it shows old pages); a new tour is to be designed (decision below) | 1B | ☑ |
| G14 | **× on an infrastructure's tab** closes it from the bar (its work stays in this browser); closed ones can be opened again or deleted from *+ Add infrastructure* | 1B | ☑ |
| G15 | **Frameworks dialog:** "About" as plain text (links shown as links) instead of "About (HTML)"; the scale in simple mode: colour and label only, reorder and remove (icons, numbers and options in expert mode); changing principles only in expert mode | 1B | ☑ |
| G16 | **Scale on or off** per assessment, a switch next to *Assessment framework*: off by default for the principles (a reflective exercise), on for interoperability (the checks fill it in); all reflections required either way | 1B | ☑ |
| G17 | **Progress bar** in the step bar: the required fields done per principle (the reflection, and the level when the scale is on) of the step's framework | 1B | ☑ |
| G18 | **Overview (the catalogue in the app):** no "Your infrastructures, compared"; a service's detail without the assessment rows, Export, Edit, Duplicate and "Assess this infrastructure", with **Edit a copy** between *Visit* and *Close* (a copy "Copy of …" as a new infrastructure, in Describe); no "The wheel shows" | catalogue, 1B | ☑ |
| G19 | **Describe:** changing the name changes the tab and the address at once | catalogue, 1B | ☑ |
| G20 | **2B's address** lands on the app's *+ Add infrastructure* (`spii-1b-principles-alignment-tool/#add`) | 2B | ☑ |
| G21 | **Review of the website** for a simple, clean, self-explaining UI (the deliverable pages are text-heavy): suggestions follow in this section, after G1–G20; all taken on (17 Dec), see the list below | overview | ☑ |

**Suggestions for the website (G21).** Measured on 17 December: the overview page has about 1,200 words, 1A about 11,000, the 2A explorer about 4,100, the 3A guidelines about 11,500 (a document, so that is fair), 3A's home 470 and 2A's home 320.

1. **One page shape for every deliverable:** a hexagon and a one-line purpose; one main action (*Open the tool*, *Read the guidelines*); a short "what is in it"; and the rest folded or on an *Archive / how it was made* page. The "This page is … feedback tracker" sentence and the "AI-assisted" note go into the footer of each page, the same everywhere.
2. **1A Values and Principles:** lead with the outcome (three values, five principles) as cards. Move the consultation story, both maturity matrices and the source archive to an archive page. Remove the paragraph that still announces "POSI+SPII merged v0.5" (it is no longer offered), and update the tool's name.
3. **3A home:** replace the draft-0.3 announcement (the guidelines are at 0.4) with one line and *Read the guidelines*. Keep the version history in a changelog. On the guidelines page, put a one-page summary (the "what to do" per recommendation, as a checklist) before Part A.
4. **2A explorer:** fold the explanations under each view, and open with one question ("Where are you in your research?") rather than the full layer story.
5. **Overview:** make *Start here* the hero (find services, or assess your infrastructure) and move "Way of working" and "About" lower or fold them. The deliverables-and-GORC section can be folded or moved to the design system.
6. **Names:** use the same names everywhere (the tool is now the *Principles Alignment Self-Assessment Tool*; the nav's 2B link opens the app), and do a link and wording check after each change.

**What was done (17 December):** 1 as read in the feedback: the Describe step has the shape of the assessments (H7); the uniform footer followed on 17 December: the design system fills `<footer data-spii-footer>` with the same text on every deliverable page (deliverable, feedback and tracker, way of working, overview, AI note). 2: 1A is short (outcome first, about 700 words), with the story, the matrices and the sources on `archive.html`. 3: the 3A home names draft 0.4 in one line with *Read the guidelines*; the version history is section 12 of the guidelines; the guidelines open with an *At a glance* checklist. 4: the 2A explorer opens with "Where are you in your research?", its explanations folded. 5: the overview's hero has the Start here actions; Way of working and About are folded. 6: 1B is the *Principles Alignment Self-Assessment Tool* everywhere, also as the deliverable's title (design system); citations of published versions keep their title. 7: a new tour (in the app's About box, Settings, `?tour=1`).

**Walking through it (choices made, say so if you want otherwise):**

- G2 and G14 together: the 1B address opens the infrastructure last worked on; with none, a new *Your infrastructure*. A closed one is not deleted, so nothing is lost by a click on ×.
- G7 and G17: the percentages leave the assessment page (also the "Well aligned"/"18% aligned" badges and the payoff line); the counts that stay are what is done, not how aligned.
- G8 and G16: with the scale off, a principle is done when its reflection is written; with the scale on, when it has a level and a reflection. Interoperability answers that the checks filled in carry their own note, so they count as done; a person can always add to it.
- G12 and G15: in simple mode the frameworks dialog is only reachable as a catalogue (to read about a framework); editing a framework, its principles or the full scale needs expert mode.
- G13: the old tour is off, also through its old link (`?tour=1` from the presentation of 2 December now simply opens the tool): it showed pages that no longer exist. Its code waits for a new tour.
- G18 is for the app (embed mode). The SURF catalogue page keeps its own Edit and Duplicate, since maintaining services is what that page is for.
- G19, the second question of the feedback (the describe form in the same layout as the assessment): proposed as a next step (decision below), after this round.

## H. Feedback of 17 December on the one app

From the walk through the app (screenshots of Describe, Interoperability and the guidelines).

| # | Feedback | Where | Status |
|---|---|---|---|
| H1 | The interoperability assessment says "Part B · Findable", but the parts mean nothing to an assessor: say what the interoperability is about. Part B is the **interoperability of the research objects in the service** (can they be found, accessed and read for reuse); Part C the **interoperability of the service** (can services talk to each other and exchange research objects). In the framework JSON and in the UI | 3B framework, app | ☑ |
| H2 | The FAIR questions are vague: ask concretely. F2: "Which of these elements are in the records of the research objects in your service?", with the elements as choices (multiple choice) | 3B framework, app | ☑ |
| H3 | G2.1 asks for a service description at an address: the Describe step makes exactly that JSON, but the explanation does not say so. "What to do" points to it (download, put on the server, list in the API catalogue) | 3B framework | ☑ |
| H4 | "Files for your web server" looks like part of the form, but it is help to meet the guidelines: set it apart | catalogue | ☑ |
| H5 | A data contract (ODCS) can be generated too, from the description and the answers on the research objects | catalogue, app | ☑ |
| H6 | The section "Principles alignment (SPII 1B)" in Describe can go: the next-step button does that | catalogue | ☑ |
| H7 | Describe in the shape of the assessments (G19, G21.1): at least the first part, the basic description, the same everywhere, so the values are the same in every report of an infrastructure | app, catalogue | ☑ |
| H10 | New input, *POSI principles and guidelines* (December 2026): level descriptions, ideas and examples for all twenty POSI principles, into the framework file; 1A shows these principles, the process goes to the archive; Contents on 1A and the 3A guidelines | 1B framework, 1A, 3A, design system | ☑ |
| H11 | 1A: context above the principles (why, the choice for POSI, the tool, SPII's help), POSI's own text visibly apart from SPII's additions | 1A | ☑ |
| H12 | Describe: a progress bar of the required fields; the form as wide as the cards, two columns on a wide screen; one bar on every step (Save, What's next with the steps not yet complete), with what the step makes (files, summary, radar) under it | app, catalogue | ☑ |
| H13 | The scale: a checkbox instead of the switch (its state could not be seen), and off by default for the interoperability guidelines too | app | ☑ |
| H14 | Data contracts that sound grown-up: G3 follows the sections of ODCS v3.2.0 (with the AI context of datacontract.com), each section pointing to what Describe, the principles and Part B already hold; the schema carries the FAIR fields with their allowed values, the servers the endpoint and protocol (OAI-PMH as a custom server); G3 cut to four (draft 0.5) | 3A, 3B framework and checks, catalogue, app | ☑ |
| H15 | The overview page: hero buttons into the page, hexagons with their pictograms that go to their cards, About SPII (what, the problem, the solution), the framework and its tools in three columns (GORC, reference model, tool, in three tints); the GORC section gone | overview, app | ☑ |
| H16 | Modular research objects (VIT^L, OXA, MIRA): the content of publications named in the scope (JATS, MECA, OXA), modular research objects to watch at the end of Part B (OXA, MIRA, nanopublications, RAiD as the graph around a research activity, with SURF as the RAiD Registration Agency for Europe), an open question for the working group | 3A, 3B framework | ☑ |
| H8 | The questions with choices: an option to fill in one's own answer | app | ☑ |
| H9 | Questions with choices for "Interoperability of the service" (Part C) too | 3B framework, app | ☑ |

**Walking through it (choices made, say so if you want otherwise):**

- H1: the parts are titled "Interoperability of the research objects in your service" and "Interoperability of the service", each with one line on what it asks; the sections lose "Part B ·" (Findable, Accessible, …; G1–G4 keep their code in brackets).
- H2: every Part B recommendation (F1–IR4) has a question and choices from the lists of the guidelines, each with its level. Ticking sets the level when the scale is on: all choices of the highest level (critical, then recommended, important, useful) → Compliant; some → Making progress; none → Not compliant. "If applicable" choices (publisher, RO-Crate) do not count. A person can still choose another level. Part C stays as it is: its checks are automatic.
- H3: "What to do" of G1.1, G1.2, G2.1, G3.1 and G3.2 ends with "In this tool: …".
- H5: the contract follows the example in the guidelines (G3.2), ODCS v3.2.0, and validates against its JSON Schema. A property is required where the answers say the records have it; with no answers, the guidelines' minimum. It is a first version to complete (schema, servers, owner), and says so.
- H8 and H9: every question ends with "Something else", a text field with its own tick; it is kept in the joint summary and does not count for the level. Part C's choices are the elements each recommendation names; what applies only where the tool offers it is marked "if applicable". Where all choices depend on that (G1.7, G3.5), ticking sets no level.
- H7: the first card (name, landing page, date, filled in by, description, research activities) is one and the same in Describe and in every assessment; in Describe the catalogue's own fields for these are hidden and follow the card. The rest of the form keeps the catalogue's fields, now as numbered sections like the assessment's.

## Order of work

1. A1 (1B back to POSI+SPII) — the most visible problem.
2. C1–C3 (guidelines) and A2 (3B form): the form follows the guidelines' structure and "what to do" texts.
3. A3 and E1 (the description form: `/.well-known/` download, PID field).
4. B1–B2 and B6 (start page, cards, GORC mapping).
5. B5, B3, B4 (levels per service, wheel views, filters).
6. D1 (Sankey).
7. F1–F3 (checks API, containers, deployment guide), then E2 once the PID service is decided.

Every step is tested (the repositories' own test workflows) and checked on the live site before it is
marked done here.

## Progress

| Date | Step | Pull requests |
|---|---|---|
| 15 Dec | Plan | [spii-overview#25](https://github.com/surf-ori/spii-overview/pull/25) |
| 15 Dec | A1 | [spii-1b-principles-alignment-tool#87](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/87), [spii-3b-toolbox-shared-tools#11](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/11), [eosc-services-catalog#25](https://github.com/surf-ori/eosc-services-catalog/pull/25) |
| 15 Dec | C1–C5 (guidelines draft 0.4) | [spii-3a-capabilities-interoperability#27](https://github.com/surf-ori/spii-3a-capabilities-interoperability/pull/27), [#28](https://github.com/surf-ori/spii-3a-capabilities-interoperability/pull/28) |
| 15 Dec | A2 (form in 3B) | [spii-3b-toolbox-shared-tools#12](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/12), [#13](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/13), [spii-design-system#21](https://github.com/surf-ori/spii-design-system/pull/21), [spii-2b-infrastructure-mapping#9](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/9), [#10](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/10) |
| 16 Dec | A3, E1, E2 (files for /.well-known/, PID field, minting) | [eosc-services-catalog#26](https://github.com/surf-ori/eosc-services-catalog/pull/26) |
| 16 Dec | B1, B2, B6 (Start here, the providers' route, the GORC mapping) | [spii-design-system#22](https://github.com/surf-ori/spii-design-system/pull/22), [spii-2b-infrastructure-mapping#11](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/11), [spii-overview#28](https://github.com/surf-ori/spii-overview/pull/28) |
| 16 Dec | B3, B4, B5 (wheel views, filters, levels per service) | [eosc-services-catalog#27](https://github.com/surf-ori/eosc-services-catalog/pull/27) |
| 16 Dec | Feedback on the journey: three steps, a bar that stays, the next step after saving; 3B = the assessment tool with the guidelines | [spii-design-system#23](https://github.com/surf-ori/spii-design-system/pull/23), [eosc-services-catalog#28](https://github.com/surf-ori/eosc-services-catalog/pull/28), [spii-2b-infrastructure-mapping#12](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/12), [spii-1b-principles-alignment-tool#88](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/88), [spii-3b-toolbox-shared-tools#14](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/14) |
| 16 Dec | D1 (Sankey starts with before · during · after) | [spii-2a-landscape-researcher-journey#22](https://github.com/surf-ori/spii-2a-landscape-researcher-journey/pull/22) |
| 16 Dec | F0 (one UI) | [eosc-services-catalog#29](https://github.com/surf-ori/eosc-services-catalog/pull/29), [spii-1b-principles-alignment-tool#89](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/89), [spii-3b-toolbox-shared-tools#15](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/15), [spii-2b-infrastructure-mapping#13](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/13), this repository's start card |
| 16 Dec | UX of the one app (round 1): a next-step button, one description for Describe and the assessments, Assessment date and Filled in by, a fixed assessment framework per step, + Add assessment, What to do | [spii-1b-principles-alignment-tool#90](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/90), [eosc-services-catalog#30](https://github.com/surf-ori/eosc-services-catalog/pull/30) |
| 16 Dec | UX of the one app (round 2): one Export (the joint summary), the service detail with one row and one button per assessment, Interoperability starting from the weekly check, achievements and badges, Finish back to the service with confetti and a dialog to save and propose for review; Start here opens the one app | [eosc-services-catalog#31](https://github.com/surf-ori/eosc-services-catalog/pull/31), [spii-1b-principles-alignment-tool#91](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/91), [spii-2b-infrastructure-mapping#14](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/14), this repository's start card |
| 17 Dec | F1, F2, F3 (checks API, containers, compose, deployment guide); the providers' heading "a connected Open Science ecosystem" | [spii-3b-toolbox-shared-tools#16](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/16), [eosc-services-catalog#33](https://github.com/surf-ori/eosc-services-catalog/pull/33), [spii-1b-principles-alignment-tool#94](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/94), [#93](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/93), [spii-2b-infrastructure-mapping#15](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/15), this repository's `deploy/` and `docs/deploy/` |
| 17 Dec | G (the principles self-assessment, feedback round of 16 Dec) | [spii-overview#34](https://github.com/surf-ori/spii-overview/pull/34), [eosc-services-catalog#34](https://github.com/surf-ori/eosc-services-catalog/pull/34), [spii-1b-principles-alignment-tool#95](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/95), [spii-3b-toolbox-shared-tools#17](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/17), [spii-2b-infrastructure-mapping#16](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/16) |
| 17 Dec | G4/G15 follow-up: “About this self-assessment” comes from each framework's JSON (`about`, plus `citation` for POSI), for every assessment, the interoperability one included | [spii-1b-principles-alignment-tool#96](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/96), [spii-3b-toolbox-shared-tools#18](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/18) |
| 17 Dec | H1–H7 (interoperability parts and questions, the helper files and a first data contract, one basic card in Describe and the assessments) | [spii-3b-toolbox-shared-tools#19](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/19), [eosc-services-catalog#35](https://github.com/surf-ori/eosc-services-catalog/pull/35), [spii-1b-principles-alignment-tool#97](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/97), [spii-design-system#24](https://github.com/surf-ori/spii-design-system/pull/24) |
| 17 Dec | G21 (website: 1A short with an archive page, 3A home and At a glance, 2A explorer, overview hero, names, a new tour) | [spii-1a-values-and-principles#4](https://github.com/surf-ori/spii-1a-values-and-principles/pull/4), [spii-3a-capabilities-interoperability#29](https://github.com/surf-ori/spii-3a-capabilities-interoperability/pull/29), [spii-2a-landscape-researcher-journey#23](https://github.com/surf-ori/spii-2a-landscape-researcher-journey/pull/23), [spii-design-system#25](https://github.com/surf-ori/spii-design-system/pull/25), [spii-1b-principles-alignment-tool#98](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/98), [#99](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/99), [eosc-services-catalog#36](https://github.com/surf-ori/eosc-services-catalog/pull/36), [spii-2b-infrastructure-mapping#17](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/17), [spii-3b-toolbox-shared-tools#20](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/20), [spii-2a-landscape-researcher-journey#24](https://github.com/surf-ori/spii-2a-landscape-researcher-journey/pull/24), [spii-1a-values-and-principles#5](https://github.com/surf-ori/spii-1a-values-and-principles/pull/5), this repository's page |
| 17 Dec | G21.1 (the same footer on every deliverable page) | [spii-design-system#27](https://github.com/surf-ori/spii-design-system/pull/27), [spii-1a-values-and-principles#6](https://github.com/surf-ori/spii-1a-values-and-principles/pull/6), [spii-1b-principles-alignment-tool#100](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/100), [spii-2a-landscape-researcher-journey#25](https://github.com/surf-ori/spii-2a-landscape-researcher-journey/pull/25), [spii-2b-infrastructure-mapping#18](https://github.com/surf-ori/spii-2b-infrastructure-mapping/pull/18), [spii-3a-capabilities-interoperability#30](https://github.com/surf-ori/spii-3a-capabilities-interoperability/pull/30), [spii-3b-toolbox-shared-tools#21](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/21) |
| 17 Dec | H8, H9 (an answer of one's own; questions for Part C) | [spii-3b-toolbox-shared-tools#22](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/22), [spii-1b-principles-alignment-tool#101](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/101), [spii-design-system#28](https://github.com/surf-ori/spii-design-system/pull/28) |
| 18 Dec | H10 (POSI guidance from the December document; 1A with the principles first and the process in the archive; Contents) | [spii-1b-principles-alignment-tool#102](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/102), [spii-design-system#29](https://github.com/surf-ori/spii-design-system/pull/29), [spii-1a-values-and-principles#7](https://github.com/surf-ori/spii-1a-values-and-principles/pull/7), [spii-3a-capabilities-interoperability#31](https://github.com/surf-ori/spii-3a-capabilities-interoperability/pull/31) |
| 18 Dec | Typos of the POSI document; H11–H13 (1A's context; Describe's progress, layout and one bar on every step; the scale as a checkbox, off by default) | [spii-1b-principles-alignment-tool#103](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/103), [spii-1a-values-and-principles#8](https://github.com/surf-ori/spii-1a-values-and-principles/pull/8), [eosc-services-catalog#37](https://github.com/surf-ori/eosc-services-catalog/pull/37), [spii-1b-principles-alignment-tool#104](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/104), [spii-3b-toolbox-shared-tools#23](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/23) |
| 19 Dec | H15 (the overview page in a new order; the app opens the step an address names) | [spii-overview#43](https://github.com/surf-ori/spii-overview/pull/43), [spii-1b-principles-alignment-tool#108](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/108) |
| 19 Dec | H14 (G3 by the sections of ODCS: guidelines draft 0.5, framework v0.5 with the core-section check, the contract generator, the app showing what each section reuses and carrying old answers over) | [spii-3a-capabilities-interoperability#32](https://github.com/surf-ori/spii-3a-capabilities-interoperability/pull/32), [#33](https://github.com/surf-ori/spii-3a-capabilities-interoperability/pull/33), [eosc-services-catalog#38](https://github.com/surf-ori/eosc-services-catalog/pull/38), [spii-3b-toolbox-shared-tools#24](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/24), [#25](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/25), [spii-1b-principles-alignment-tool#109](https://github.com/surf-ori/spii-1b-principles-alignment-tool/pull/109) |
| 23 Dec | H16 (modular research objects in the guidelines) | [spii-3a-capabilities-interoperability#34](https://github.com/surf-ori/spii-3a-capabilities-interoperability/pull/34), [spii-3b-toolbox-shared-tools#26](https://github.com/surf-ori/spii-3b-toolbox-shared-tools/pull/26) |

## Decisions needed


- **E2:** decided: SURF's PID service (Handle, ePIC), with PIDINST as the guide for the metadata. Still needed: a prefix and the credentials (as repository secrets `PID_API`, `PID_PREFIX`, `PID_USER`, `PID_PASSWORD` of the catalogue, and `PID_MINT_TOKEN` where the API runs). SURF's implementation page on the servicedesk wiki could not be read here (it blocks automated visitors), so the details of SURF's API (address, authentication) are to be confirmed against it.
- **C3:** which "(under discussion)" passages are settled.
- **Hosting:** where Ivar's team runs the two backends, under which host name (`services.eosc.nl` is assumed), with the egress rule for the checks API: see [the deployment guide](../deploy/README.md#decisions-for-the-team-that-runs-it). Until then, the sites stay on GitHub Pages and the backends run nowhere public yet.
