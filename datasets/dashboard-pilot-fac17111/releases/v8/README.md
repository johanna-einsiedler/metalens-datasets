# dashboard pilot — release v8

Frozen on 2026-12-04 · content sha256 `ad7eb7436fff1f90fbed966854fd001c3c94b178e5e4b36f1819fdb62d88f737` · AI-only · 168 papers

## How to cite

[author] (2026). dashboard pilot (version 8) [Data set]. Metalens. https://metalens.tech/dataset?id=fac17111-7c6d-4b8c-84d4-64cf90f1e5de

## Files

- `release.json` — what this release is, and per row layout the columns it offers
- `tables/entries.json` — one row per task (395 rows)
- `tables/arms.json` — one row per arm (1258 rows)
- `tables/outcomes.json` — one row per outcome (2369 rows)
- `tables/results.json` — one row per result (12623 rows)
- `evidence.json` — the quote, page and source behind every cell that has one (`cells[unit][row index][column]` → `items`)

Quotations are cut to at most 200 characters around the extracted value, the snippet length publishers' text-and-data-mining terms allow for published output; a cut end is marked with an ellipsis. The full quotations are kept with the dataset on Metalens, where its owner reviews them against the papers.

Every value was extracted from the cited paper; columns marked `derived` are computed from extracted values by the stated formula. Made with Metalens.
