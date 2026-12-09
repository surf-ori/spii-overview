# CLAUDE.md

Agent context for working on the `spii-overview` repository.

## Check before you publish (rule, 2026-11-30)

Slips such as a wrong short link in a QR code cost the maintainer's trust, so:

- **Take what the maintainer supplies literally.** A QR code, link, name, ORCID, DOI or other identifier is copied exactly, never retyped. If it has to be converted (for example a supplied QR SVG restyled for the slides), check afterwards that the result matches the original exactly: decode the QR code and compare the text.
- **Open or decode every link and QR code before publishing.** That means fetching each URL and checking it does not return a 404 without a login, and decoding each QR code from the rendered page. In your report, say what you checked and how.
- **Not checked is not done.** Anything you could not check is named explicitly as unchecked, and never reported as working.

## What this repo is

A static, single-page overview of the six SPII deliverables, meant to be published as
`index.html` via GitHub Pages. `index.html` is built and lives at the repo root (see
`docs/superpowers/specs/2026-09-16-index-page-design.md` and
`docs/superpowers/plans/2026-09-16-spii-index-page.md` for the design rationale and how it was
built). `test-index.mjs` is its check script — run `node test-index.mjs` after any edit. See
`README.md` for the project background and the deliverables table.

## The six deliverables — canonical structure

Two rows of three, each column a pair: the tool in row 2 operationalises the reference-model
item directly above it in row 1.

```
Reference Model:  1a Values and Principles      2a Landscape of Open Science      3a Practical Interoperability
                                                   infrastructures                   Guidelines
Tools:            1b Principles Alignment        2b Mapping of Infrastructures &   3b Interoperability
                     Assessment Tool                Infrastructure development        Assessment Tool
                     (tool for 1a)                  projects (tool for 2a)            (tool for 3a)
```

Keep this pairing (1a↔1b, 2a↔2b, 3a↔3b) visible in any layout — it's the whole point of the
page, not an implementation detail.

Source material: the uploaded document *"Towards a reference model for an open science
infrastructure"* (SPII, version 20-07-2026) describes the reference model's four deliverables
(shared guiding principles; reference model; mapping/landscape overviews; interoperability
framework + self-assessment tools) that this 1a–3b structure was distilled from. If deliverable
names or scope change, that source document is the one to re-check against, not this file.

## Language and audience

English throughout — the page is for an international/EU Open Science audience, not just
Dutch stakeholders.

## Status — done, pending GitHub Pages

`index.html` is complete and reviewed. What's outstanding is entirely administrative: an org
owner or repo admin needs to enable GitHub Pages (repo Settings → Pages → Source: "Deploy from
a branch" → Branch: `main` → folder `/ (root)`) once this branch is merged. See `TODO.md`.

## Conventions

- Keep the page a single self-contained static file (no build step) unless a real need for
  more emerges — this is a small overview page, not an application.
- Don't touch `.claude/skills/developing-overview-html/` — it documents an unrelated
  DuckDB-WASM/DuckLake catalog browser (also confusingly named `overview.html`) that has
  nothing to do with this project's deliverables page. Flagged in `TODO.md` for cleanup;
  ignore it otherwise.

## Look and navigation (2026-11-26)

`index.html` loads the [SPII design system](https://surf-ori.github.io/spii-design-system/) (`spii.css`, `spii-nav.js`): the shared top bar with the menu and theme choice, the floating Feedback button (it opens `.github/ISSUE_TEMPLATE/feedback.yml`, field `feedback`) and the favicon. Dark tokens apply under `:root[data-theme="dark"]` and, for "system", under the dark-mode media query. The hero diagram keeps its six polygons, each now a link to its deliverable that shows the deliverable's colour and pictogram on hover or focus (geometry and pictograms from the design system's `tools/build-assets.py`). Each card carries its deliverable's hexagon and colour (`data-deliverable` on `.deliv-cell`).

The GORC elements of each deliverable (primary and secondary, from the design system's `spii-deliverables.json`, `deliverables[].gorc`) show on each card and in the section `#gorc` (honeycomb, a button per deliverable, matrix). Both are built by a script from `SPII.deliverableGorc`; without the design system the section stays hidden and the cards stay as they are.
