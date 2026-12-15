# Plan: two routes, two assessments (December 2026)

From the feedback session with Jason and Maurits on 15 December 2026. This page says what we change,
in which repository, in what order, and how far we are. It is updated as each step lands.

**Status:** ☐ to do · ◐ in progress · ☑ done (merged and checked live) · ⚑ needs a decision

## What went wrong

Two things got mixed up while building the journey between the tools:

1. **1B lost POSI+SPII.** The current 1B interface loads its frameworks from a fixed list, and the
   POSI+SPII merged framework (`posi+spii-merged-v0.5.json`, id `posi-spii`) is not on it. The file is
   still in the repository, but the tool no longer offers it.
2. **The interoperability form ended up in 1B.** 3B links each report to 1B together with the
   interoperability framework, so 1B opens on interoperability instead of on the principles. The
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
| A1.1 | Put POSI+SPII back in 1B as the first and default framework (also SPII Alignment v0.3 and SPII v0.1, which dropped off the same list) | 1B | ☐ |
| A1.2 | 1B no longer opens the interoperability framework: 3B stops sending it, and the journey's "Align" step always opens POSI+SPII | 1B, 3B | ☐ |
| A1.3 | Answers already given in 1B on interoperability stay readable and move to 3B on import (nothing is lost) | 1B, 3B | ☐ |
| A2.1 | The interoperability assessment form in 3B: one question per guideline, grouped Part B (research objects) and Part C (the service), answers saved as you go, export via the shared export (Word, PDF, Markdown, JSON) | 3B | ☐ |
| A2.2 | Button **Run the automatic checks**: runs the checks (in the browser where possible, otherwise through the checks API) and fills in the answers it can; a person can overrule each answer | 3B | ☐ |
| A2.3 | For each guideline, **What to do**: the concrete steps for a provider (in `improvementAction` in the framework JSON), shown in the form and in the report | 3A, 3B | ☐ |
| A3 | From the service description form: **Download for `/.well-known/`**: the API catalogue (`/.well-known/api-catalog`, RFC 9727 Link Set) and the service description it points to (EOSC service profile JSON), with a short "where to put these" note | catalogue | ☐ |

## B. One entry, two routes

| # | Step | Repository | Status |
|---|---|---|---|
| B1 | Start page "Researcher or infrastructure provider?" on the 2B site. The choice is remembered; links straight to a service (`#edit=`, `#map=`) skip the question. The overview page links to it | 2B, overview | ☐ |
| B2 | Provider route: the three cards (Describe · Align · Assess), each with a GORC mini-card that highlights its elements | 2B, design system | ☐ |
| B3 | Researcher route: the wheel switches between three views, with all services plotted: **Normal** (as now), **Principles alignment** (coloured by POSI+SPII level), **Interoperability** (coloured by interoperability level) | catalogue | ☐ |
| B4 | Filters on principles alignment level and on interoperability level | catalogue | ☐ |
| B5 | Where the levels come from: each service in the catalogue gets a short summary of its latest assessments (level, date, link to the report). Interoperability from 3B's published reports; principles from a 1B report the provider adds in the description form | catalogue, 1B, 3B | ☐ |
| B6 | The GORC mapping below, in the design system's `spii-deliverables.json` (so the overview, the 1A page and the cards all show it) and in the taxonomy where it applies | design system, overview, 2A | ☐ |

GORC elements per route (from the feedback):

| Route | Primary GORC elements | Also |
|---|---|---|
| 1 Describe (2A landscape, 2B) | Services & tools · ICT infrastructure (compute, storage, AAI) · Research objects | |
| 2 Align (1A principles, 1B) | Governance · Engagement (researcher-centric) · Human capacity · Rules of participation · Sustainability | |
| 3 Assess (3A guidelines, 3B) | Interoperability · Standards & conventions | Research objects (Part B) · Services & tools and ICT infrastructure (Part C) |

## C. The interoperability guidelines

| # | Step | Repository | Status |
|---|---|---|---|
| C1 | **Part B = research objects** (interoperability and standards of what a service holds: publications, data, software) and **Part C = the service** (interoperability of the tool itself). Each part opens with its GORC tiles highlighted: Part B research objects + standards/interoperability; Part C services & tools + standards/interoperability (and ICT for access) | 3A, 3B | ☐ |
| C2 | **What to do** for each guideline: "as an infrastructure provider, concretely: …" (steps, the easiest route, an example file). The same text feeds A2.3 | 3A | ☐ |
| C3 | Take over the changes in Maurits's version of 15 December (see the comparison below) | 3A | ☐ |
| C4 | Keep the addition that the EOSC Federation resource catalogue guidelines (the OpenAIRE Guidelines) lead for literature, data and software: **already in Maurits's version and in ours (F3); kept** | 3A | ☑ |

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
| D1 | The Sankey (alluvial) diagram in the 2A explorer starts with the three research phases **before · during · after** (the taxonomy's existing grouping of the stages), then the lifecycles | 2A | ☐ |

## E. PIDs for services

| # | Step | Repository | Status |
|---|---|---|---|
| E1 | A PID field in the service description (DOI, Handle, …), stored as `alternativeIdentifiers` in the EOSC model, shown on the card and in the `/.well-known/` files | catalogue | ☐ |
| E2 | **Mint a PID** button where the backend is configured for it (DataCite, with a test account first); without configuration the button is not shown | catalogue API | ⚑ which PID service and whose account (SURF's DataCite membership?) |

## F. Architecture and deployment

**Question:** do we still split the tools over three repositories, with separate UI and backends?

**Proposal: yes, three tool repositories, and no further split.** Each repository holds one tool, its UI
(static files) and, where it has one, its backend in its own folder and its own container. A separate
repository per backend would mean versions that must move in lockstep, for no gain at this size.

| Repository | UI | Backend |
|---|---|---|
| `eosc-services-catalog` | the catalogue app (one code, two jackets: SURF and SPII) | catalogue API (`api/`, FastAPI): catalogue, scrape, PID minting; the weekly walk |
| `spii-2b-infrastructure-mapping` | the SPII jacket, the start page | — (uses the catalogue API) |
| `spii-1b-principles-alignment-tool` | the principles alignment | — |
| `spii-3b-toolbox-shared-tools` | the interoperability assessment | checks API (new: a small FastAPI wrapper around `spii_check`, for the checks a browser cannot do) |
| `spii-design-system` | shared look, journey bar, export/import | — |
| `spii-3a-…`, `spii-2a-…`, `spii-1a-…` | guidelines, taxonomy, principles (content) | — |

| # | Step | Repository | Status |
|---|---|---|---|
| F1 | The checks API: `POST /api/check {address}` returns the same report as the command line; same safety rules (public addresses only) | 3B | ☐ |
| F2 | A `Dockerfile` for each backend and one `compose.yaml` that runs both | catalogue, 3B, overview | ☐ |
| F3 | **Deployment guide for Ivar's team** (`docs/deploy/`): what runs where, the static sites, the two containers, settings (allowed origins, PID account), health checks, updating | overview | ☐ |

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

## Decisions needed

- **E2:** which PID service mints service PIDs, and under whose account.
- **C3:** which "(under discussion)" passages are settled.
- **Hosting:** where Ivar's team runs the two backends (until then, the sites stay on GitHub Pages and
  the backends run nowhere public yet).
