# AIDE Term Project – Istanbul Airbnb Price Pipeline

**Group:** Ayberk Katmerler (5003240004) · Cafer Akdaş (5003240005)
**Dataset:** Inside Airbnb – Istanbul, snapshot 2026-09-25, CC BY 4.0 – https://insideairbnb.com/get-the-data/
**Task:** Regression – predict nightly listing price (`price`). **Sensitive variable:** district (`neighbourhood_cleansed`) / Asian–European side. **Strategy:** ELT.

## How to run
1. Open `notebooks/pipeline.ipynb` in Google Colab (File → Open notebook → GitHub, or upload).
2. Runtime → Run all. The first cells install `shap`, create the folders and download the raw files into `data/raw/` (not committed, see `data/raw/README.md`).
3. Running time: about 5–10 minutes on a free Colab runtime.

## Outputs
| File | Content |
|---|---|
| `data/staging/listings_clean.csv` | cleaned listings joined with review aggregates (24,428 rows) |
| `data/curated/model_table.csv` | model table: id, 23 numeric + 3 categorical features, price |
| `data/curated/model_table_k5.csv` | privacy version, k ≥ 5 (23,491 rows) |
| `docs/profile_listings.csv` | Task 1 profile (types, missing values, unique counts) |
| `docs/row_log.csv` | row counts after each cleaning step with reasons |
| `docs/figures/` | permutation importance, SHAP waterfalls, error by district |

## Repository structure
```
data/raw/        download link for original files (README.md)
data/staging/    cleaned data
data/curated/    final model tables
notebooks/       pipeline.ipynb (Tasks 1–5)
docs/            datasheet.md, model_card.md, threat_map.md, report.pdf, slides.pdf, figures/
prompts.md       AI use log
```

## Results in one line
Random Forest MAE 1,735 TRY vs 3,037 for the median baseline (MAPE 0.34 vs 0.83); k ≥ 5 version MAE 1,856.
