# Model Card – Istanbul Airbnb Nightly Price Regressor

## Model details
- scikit-learn `RandomForestRegressor` (200 trees, `min_samples_leaf=3`, `random_state=42`) inside a Pipeline.
- Preprocessing: median imputation for numeric features, most-frequent imputation + one-hot encoding for categorical features (categories with < 50 rows grouped as "infrequent"). All preprocessing is fitted on the training set only.
- Target: log(1 + price); predictions are converted back with exp(x) − 1.
- Baseline: `DummyRegressor` (always predicts the training median).

## Intended use
Course project (AIDE) demonstrating an end-to-end data pipeline with explanations and an ethics review. **Not** intended for real pricing, lending, tax or regulatory decisions.

## Training and test data
- 24,428 listings after cleaning (Inside Airbnb Istanbul, 2026-09-25).
- Random 80/20 split (`random_state=42`): 19,542 train / 4,886 test.
- 26 input features: 23 numeric (capacity, bedrooms, beds, bathrooms, shared bath, number of amenities, minimum/maximum nights, availability, review counts and scores, host superhost/verified, host listing count, years as host, days since last review, listing age, latitude, longitude) and 3 categorical (district, room type, property type).

## Performance (test set)
| Model | MAE (TRY) | MAPE | R² (log price) |
|---|---|---|---|
| Baseline (median) | 3,037 | 0.832 | 0.000 |
| Random Forest | **1,735** | **0.337** | **0.667** |
| Random Forest, k ≥ 5 privacy version* | 1,856 | 0.344 | 0.658 |

*Latitude/longitude removed, quasi-identifiers generalised, 937 rows suppressed; its test set has 4,699 rows, so the comparison is approximate.

## Most important features (permutation importance, drop in R²)
1. minimum_nights (0.382) – listings that require 28+ nights (32.5% of listings) have a much lower nightly price (median 2,117 vs 4,475)
2. room_type (0.116)
3. bedrooms (0.113)
4. accommodates (0.088)
5. longitude (0.054), then n_amenities (0.048), latitude (0.042), calculated_host_listings_count (0.038)

## Fairness (test set, MAPE)
- European side 0.33 (n = 4,052) vs Asian side 0.38 (n = 834).
- By district: Beyoglu 0.25 (n = 1,383), Kadikoy 0.30, Sisli 0.32, Bahcelievler 0.32, Besiktas 0.35, Esenyurt 0.37, Fatih 0.39, Uskudar 0.42, Other (31 smaller districts) 0.42.
- Pattern: the model is most accurate where it has the most data; small districts get worse predictions.

## Limitations
- One city, one snapshot; listed price ≠ price paid; currency assumed TRY.
- Very large errors on unusual listings: worst test case is a Fatih hotel room, true 2,200 vs predicted 43,771 (1,890% error). SHAP shows the model learned that a specific host profile (21 listings, hotel room, 1-night minimum) is "expensive" because some of that host's listings carry ≈ 56,000–64,000 prices – most likely wrong or placeholder prices in the data.
- `calculated_host_listings_count` partly acts as a host identifier, so the model can memorise individual hosts.
- Explanations (SHAP, permutation importance) show associations in the model, not causes.

## Ethical considerations
- Districts with less data get less accurate prices, which could disadvantage hosts in those areas if the model were used for pricing.
- Location features may reproduce existing price gaps between districts.
- Exact coordinates and rare feature combinations allow re-identification of listings; the k ≥ 5 version reduces this at a cost of ~7% higher MAE.
