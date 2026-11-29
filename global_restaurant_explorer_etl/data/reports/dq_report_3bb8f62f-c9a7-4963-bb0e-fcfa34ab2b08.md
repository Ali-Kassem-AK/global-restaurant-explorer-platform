# ETL Data Quality & Execution Report — Batch `3bb8f62f-c9a7-4963-bb0e-fcfa34ab2b08`

**Status:** `SUCCESS`  
**Mode:** `full` | **Dry Run:** `False`  
**Source File:** `zomato_cleaned.csv` (`f00c5c9edcbe8f741772f5bc983d988d6d05b4ea63a22ef5652fc8319ee81655`)  
**Database Dialect:** `mysql` | **Storage Backend:** `local`

## 1. Record Processing Summary

| Metric | Count |
| :--- | ---: |
| Extracted Rows | 9,550 |
| Accepted Rows | 9,550 |
| Quarantined (Rejected) Rows | 0 |
| Silver Restaurants Inserted | 0 |
| Silver Restaurants Updated | 0 |
| Silver Restaurants Unchanged | 9,550 |

## 2. Data Quality Findings

| Severity | Count |
| :--- | ---: |
| CRITICAL | 0 |
| ERROR | 0 |
| WARNING | 497 |
| INFO | 14 |

### Issues by Type

| Issue Type | Count |
| :--- | ---: |
| `MISSING_COORDINATES` | 497 |
| `MISSING_CUISINES` | 9 |
| `DUPLICATE_CUISINE_IN_ROW` | 5 |

## 3. Gold Layer Verification

| View Name | Row Count | Query Latency (ms) |
| :--- | ---: | ---: |
| `v_restaurant_explorer` | 9,550 | 54.93 |
| `gold_restaurant_search` | 9,550 | 360.16 |
| `gold_city_restaurant_stats` | 141 | 98.78 |
| `gold_country_restaurant_stats` | 15 | 124.98 |
| `gold_cuisine_stats` | 145 | 140.65 |
| `gold_price_range_stats` | 4 | 30.17 |
| `gold_rating_distribution` | 33 | 28.59 |
| `gold_geographic_coverage` | 141 | 74.48 |

## 4. Stage Execution Timings

| Stage | Duration (ms) |
| :--- | ---: |
| `extract` | 77.14 |
| `bronze` | 9.75 |
| `validate` | 1320.38 |
| `transform` | 270.81 |
| `silver_load` | 1618.12 |
| `gold_refresh` | 969.93 |
| `total_pipeline` | 5239.95 |
