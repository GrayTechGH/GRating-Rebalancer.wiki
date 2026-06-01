# Series Correction

Series correction adjusts later books in a series when the library data suggests series-position inflation.

## Controls

![Series tab before run](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/series-run_start.png)

- `Series correction`: turns series-position penalties on or off.
- `Correction strength`: controls how strongly learned penalties apply.
- `Rerank after series penalties`: reranks the optional Rating field after penalties when enabled. When disabled, direct penalty values are written.

## Preview Table

After map data is available, the table shows learned position bias and the correction amount at the current strength.

![Series tab with mapped data](https://raw.githubusercontent.com/GrayTechGH/GRating-Rebalancer/main/_wiki_resources/images/series-mapped.png)

The table is a preview of learned map data. It does not mean every selected book will receive that exact penalty; vote counts, retention, and available series data also matter.
