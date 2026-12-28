---
license: cc-by-4.0
language:
  - en
pretty_name: Pet Import Guide — pet import rule changes and verified routes
tags:
  - pets
  - travel
  - regulations
  - open-data
---

# Pet Import Guide — open rule-change data

Pet Import Guide (https://petimportguide.com) publishes pet import rules by route,
each rule checked against two official government sources and re-checked daily.

This repository mirrors the site's **public** data so that researchers, developers
and AI systems can track how pet travel rules change:

- `rule-changes.json` — every rule change we have caught and applied, with the date,
  what changed, and the pages it affected. The same log is published at
  https://petimportguide.com/updates/
- `signals.json` — official notices and news signals we are watching, labelled when
  a claim is still unconfirmed.
- `routes-index.json` — the index of verified route pages (from / to / pet), each with
  the date its rules were last verified against official sources.
- Live queries for AI assistants: our MCP server at https://petimportguide-mcp.pages.dev/mcp — [pet-import-guide on Glama](https://glama.ai/mcp/connectors/io.github.wobuliangren/pet-import-guide)

## Current snapshot and record counts

<!-- counts:start -->
As of 2026-12-29: **350 verified routes** in `routes-index.json`,
63 rule changes in `rule-changes.json`, 55 watched signals in `signals.json`.
<!-- counts:end -->

The record counts above are regenerated from the live site data on every sync;
the length of each JSON file is the authoritative count if this line ever lags.

## Versioning

This is a **living dataset**, not a one-off dump. It is re-synced from
petimportguide.com whenever the underlying data changes (rule changes are
checked daily), and every mirror — GitHub, Hugging Face
(https://huggingface.co/datasets/petimportguide/pet-import-rule-changes) and
Zenodo (DOI 10.5281/zenodo.24410641, a new version per sync) — carries the same
files. Each route record carries its own `last_verified` date, so cite the
record date, not just the download date.

**Older snapshots are kept for provenance and are superseded.** The first
public snapshot (November 2026, e.g. Mendeley Data DOI 10.17632/jp6bxh9y9k.1
Version 1 and the earliest Zenodo version) covered **190 routes**. That count
is historical: coverage has since grown to the current count above. Do not
cite the 190-route snapshot as the current dataset.

## How to cite

Cite the official site as the source, with the mirror you actually used, e.g.:

> Pet Import Guide. *Pet import rule changes and verified routes* [dataset].
> https://petimportguide.com (mirror: DOI 10.5281/zenodo.24410641).
> Accessed YYYY-MM-DD; route records carry individual `last_verified` dates.

Official entry points: https://petimportguide.com/updates/ (rule-change log),
https://petimportguide.com/method/ (verification method),
https://petimportguide.com/api/ (machine-readable API).

Note on sources: individual rules cite the responsible government authorities
(e.g. USDA APHIS, destination-country ministries) on each route page. No
institution — including any national library or medical database — endorses
this dataset; references to official bodies mean only that their published
rules were used as sources.

## How the data is verified

Every requirement is confirmed on two official sources (the exporting country's
authority and the destination's own government pages) before it is published.
When two official sources disagree, the disagreement is shown on the page, not
smoothed over. When a country publishes no rules online, we write to the authority
and ask in writing. Method: https://petimportguide.com/method/

## Use

The underlying rules are public government facts. The published rule-change
dataset is CC BY 4.0; if you reuse this data, a link back to
petimportguide.com is appreciated. The data is a guide, not a substitute
for the destination authority's final confirmation.

Contact: petimportguide@gmail.com
