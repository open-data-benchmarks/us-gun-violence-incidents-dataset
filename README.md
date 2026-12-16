# US Gun Violence Incidents Granular Location & Casualty Dataset (260K+ Records)

> Incident-level public records covering 260,000+ US gun violence events with geolocation and characteristics — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-239,677-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`239,677` total rows, `27.6 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/us-gun-violence-incidents-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `gun-violence-data_01-2013_03-2018.parquet` | 239,677 | 27.63 MB | [Download Parquet](https://github.com/open-data-benchmarks/us-gun-violence-incidents-datas |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `gun-violence-data_01-2013_03-2018.parquet` | 239,677 | 27.63 MB | incident_id, date, state, city_or_county, address |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/us-gun-violence-incidents-dataset/releases/download/v2026.12/gun-violence-data_01-2013_03-2018.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("gun-violence-data_01-2013_03-2018.parquet")
```

## Schema Preview (`gun-violence-data_01-2013_03-2018.parquet`)

| Column | Parquet Type |
| --- | --- |
| `incident_id` | `VARCHAR` |
| `date` | `VARCHAR` |
| `state` | `VARCHAR` |
| `city_or_county` | `VARCHAR` |
| `address` | `VARCHAR` |
| `n_killed` | `VARCHAR` |
| `n_injured` | `VARCHAR` |
| `incident_url` | `VARCHAR` |
| `source_url` | `VARCHAR` |
| `incident_url_fields_missing` | `VARCHAR` |
| `congressional_district` | `VARCHAR` |
| `gun_stolen` | `VARCHAR` |
| `gun_type` | `VARCHAR` |
| `incident_characteristics` | `VARCHAR` |
| `latitude` | `VARCHAR` |
| `location_description` | `VARCHAR` |
| `longitude` | `VARCHAR` |
| `n_guns_involved` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-gunvio-d&utm_source=github&utm_medium=dataset&utm_campaign=us-gun-violence-incidents-dataset) for structured `news` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset jameslko/gun-violence-data and original public platform records) and enriched with reproducible refresh tooling._
