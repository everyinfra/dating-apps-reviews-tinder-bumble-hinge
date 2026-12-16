# Dating Apps User Reviews Dataset (Tinder, Bumble & Hinge)

> Cross-app mobile store user reviews and star ratings comparing Tinder, Bumble, and Hinge — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-10,709-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`10,709` total rows, `0.6 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/dating-apps-reviews-tinder-bumble-hinge/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `dating_app_reviews_sentiment.parquet` | 10,709 | 0.61 MB | [Download Parquet](https://github.com/everyinfra/dating-apps-reviews-tinder-bumble-hinge/r |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `dating_app_reviews_sentiment.parquet` | 10,709 | 0.61 MB | app_name, review_text, rating, sentiment, is_satisfied |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/dating-apps-reviews-tinder-bumble-hinge/releases/download/v2026.12/dating_app_reviews_sentiment.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("dating_app_reviews_sentiment.parquet")
```

## Schema Preview (`dating_app_reviews_sentiment.parquet`)

| Column | Parquet Type |
| --- | --- |
| `app_name` | `VARCHAR` |
| `review_text` | `VARCHAR` |
| `rating` | `VARCHAR` |
| `sentiment` | `VARCHAR` |
| `is_satisfied` | `VARCHAR` |
| `review_word_count` | `VARCHAR` |
| `review_char_len` | `VARCHAR` |
| `thumbs_up` | `VARCHAR` |
| `posted_at` | `VARCHAR` |
| `column9` | `VARCHAR` |

## Query Live Updates Directly from AI Agents & API

Use these Parquet files for historical baselines, and query today's live incremental records straight via [EveryInfra Unified Data API & MCP](https://everyinfra.com/?ref=g3-gh-dating-b&utm_source=github&utm_medium=dataset&utm_campaign=dating-apps-reviews-tinder-bumble-hinge) — Collect live App Store & Google Play user reviews across any mobile app via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset samartalwar/dating-app-reviews-tinder-bumble-and-hinge and original public platform records) and enriched with reproducible refresh tooling._
