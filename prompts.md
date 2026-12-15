# AI Use Log (prompts.md)

**Tool:** Claude

For each important use: the prompt, what the AI gave, what we changed, how we checked.

---

## 1. Choosing a dataset
**Prompt:** We pasted the registration announcement and wrote: "help our group choose a topic and dataset for our ai and data engineering and ethics class".
**AI output:** A comparison of two datasets that meet the rules (Inside Airbnb Istanbul vs UCI Default of Credit Card Clients) with licence, task, target, sensitive variable and ETL/ELT suggestion.
**What we changed:** We picked Inside Airbnb Istanbul (local data, real cleaning work) and filled in our row in the sheet ourselves.
**How we checked:** Opened the Inside Airbnb page to confirm the licence (CC BY 4.0) and the snapshot; loaded the file in Colab: 27,232 rows × 90 columns (≥ 5,000 rows, ≥ 8 features).

## 2. Pipeline code for Tasks 1–5
**Prompt:** "we can start now, we will be doing colab codes first"
**AI output:** Colab code cells for: download + profile (Task 1); cleaning, review join, row log and assert checks (Task 2); median baseline vs Random Forest (Task 3); permutation importance + SHAP for three cases (Task 4); error by side/district and k-anonymity (Task 5). The AI also pointed out leaking columns (price_quote_*, estimated_revenue_l365d).
**What we changed:** Nothing in the logic at first – we ran it cell by cell to see whether it works.
**How we checked:** All 5 asserts passed; row log adds up (27,232 → 24,553 → 24,428); the fairness tables and k values printed in our notebook matched the numbers the AI reported from its own run.

## 3. k-anonymity stayed at 1
**Prompt:** We pasted our notebook output, which showed "k before: 1 | rows with k=1: 2516 / k after: 1".
**AI output:** A new Task 5 cell: coarser districts (districts with < 300 listings → Other-Asian / Other-European), hotel and shared rooms merged into private room, capacity and host-year bands, bedrooms capped at 3, lat/lon removed, then suppression of rows still in groups smaller than 5, and retraining.
**What we changed:** Replaced our old generalisation cell with this one and saved the result as `data/curated/model_table_k5.csv`.
**How we checked:** Re-ran: k = 5, 937 rows suppressed (3.8%), 23,491 rows left; MAE rose from 1,735 to 1,856.

## 4. Filling in the report, docs and slides
**Prompt:** "fill all the blanks and write drafts for report and presentation"
**AI output:** Permutation importance results, SHAP reading of the three cases (incl. why the wrong case is wrong), datasheet, model card, threat map, README, this log, the 2-page report, slides and a presentation script. It also gave a replacement Task 4 cell that selects the three cases by listing ID so our notebook explains the same listings as the report.
**What we changed:** Added our names, student numbers and contribution statement.
**How we checked:** Compared every number in the report and slides with the outputs of our own notebook run; read through each document so that we can explain it in the oral exam.

---

### Our rules for AI use
- We do not paste raw personal data into the chat – only aggregated outputs and error messages.
- Every number in our report comes from our own notebook run.
