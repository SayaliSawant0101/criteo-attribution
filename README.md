# Criteo Attribution — Consolidated README

> End-to-end project pipeline turning raw Criteo logs into **attribution**, **campaign planning insights**, and **customer segments** that are **BI/activation-ready**.

---

## 📚 Table of Contents

* [Project Goals](#project-goals)
* [Data & Folder Layout](#data--folder-layout)
* [Pipeline Overview](#pipeline-overview)
* [Notebooks & Key Outputs](#notebooks--key-outputs)
* [Model Performance & QA](#model-performance--qa)
* [BI Exports](#bi-exports)
* [How to Run](#how-to-run)
* [Parameters & Defaults](#parameters--defaults)
* [Assumptions, Checks & Limits](#assumptions-checks--limits)
* [Next Steps](#next-steps)

---

## Project Goals

1. **Make the raw dataset usable at scale** (memory efficiency, Parquet).
2. **Build user journeys** and **multi-touch attribution** (rules + model-based + Shapley).
3. Turn attribution into **planning artifacts** (ROI, scale/trim, assist vs closer).
4. **Model conversion propensity** and use SHAP to derive **data-driven credit**.
5. **Segment users** into actionable clusters and **export audiences**.

---

## Data & Folder Layout

```
data/
  raw/         # original TSV
  interim/     # parquet-converted impression table
  processed/   # journeys (all / converted)
  meta/        # campaign_channels.csv (id → channel mapping)

artifacts/
  bi_exports/  # CSVs for dashboards & planning
  models/      # trained models, preprocessors, scalers
```

**Dataset (from EDA):**

* ~16.4M impressions, 22 columns; ~6.1M users; ~675 campaigns
* Clicks ~36% of impressions; Conversions ~4.9% (journey-level conv ~11.8%)
* `-1` used as placeholder for “no event”

---

## Pipeline Overview

1. **01 – Data Preprocessing & EDA**
   Convert TSV → Parquet, optimize dtypes, sanity checks, KPI baselines, time-series aggregates.

2. **02 – Build User Journeys**
   Stitch impressions → ordered journeys with sequences (`campaign_seq`, `click_seq`, `cost_seq`, …).
   Save: `journeys_all.parquet`, `journeys_converted.parquet`.

3. **03 – Rule-Based Attribution (with fixes)**
   First/Last/Linear/Time-decay per journey; integrity checks; join spend; compute ROI; tiering; **assist vs closer**.

4. **04 – Model-Based Attribution (LogReg + XGBoost + SHAP)**
   Engineer path features, train models, calibrate probabilities, compute SHAP; aggregate to campaign credit.

5. **05 – Monte-Carlo Shapley on Journeys**
   Game-theoretic per-journey credit via permutations over touchpoints.

6. **Task 1.5 – Single Pipeline Comparison**
   Merge **rules vs SHAP** (and optional Shapley), compute **ROI at campaign/channel**, heatmaps, **gainers/losers** vs last-touch; helper to build `campaign_channels.csv`.

7. **06 – User Features, Clustering & Audience Exports**
   Roll journeys up to user-level metrics, add top-K campaign mix, cluster (MiniBatchKMeans), label clusters, **export audiences**.

---

## Notebooks & Key Outputs

### 01 — Data Preprocessing & Exploratory Analysis

* **Outputs:**

  * `data/interim/pcb_dataset.parquet`
  * `agg_campaign.csv`, `agg_campaign_time.csv`
* **Highlights:** Memory-efficient schema, KPI baselines (CTR, CVR, CPC, CPA, ROAS), campaign/day rollups.

### 02 — Build User Journeys (Path Stitching)

* **Outputs:**

  * `data/processed/journeys_all.parquet` (≈6.8M rows)
  * `data/processed/journeys_converted.parquet` (≈806k rows)
* **Highlights:** One row = one journey with ordered sequences + summary stats.

### 03 — Attribution over Journeys (Rules, with Fixes)

* **Rules:** `first_touch`, `last_touch`, `linear`, `time_decay_d0.5` (+ options `CLICKS_ONLY`, `DEDUP`)
* **Integrity:** Per (uid, conversion_id, rule) credits **sum to 1.0**; duplicates dropped by (`uid`, `conversion_id`).
* **Outputs:**

  * `bi_exports/campaign_attribution_rules.csv` (campaign credits)
  * `bi_exports/campaign_attribution_performance.csv` (join spend → ROAS_attr, CPA_attr)
  * `bi_exports/campaign_attribution_tiers.csv` (quartiles + scale/trim)
  * `bi_exports/campaign_recommendations_with_assist.csv` (assist vs closer index merged)
* **Planning:** Leaderboards, **Scale/Trim/Hold**, **assist-heavy** safeguards.

### 04 — Model-Based Attribution (Propensity + SHAP)

* **Models:**

  * **Logistic Regression (balanced)** + OneHot(Top-K) + StandardScaler

    * Test AUC ≈ **0.872**, PR-AUC ≈ **0.560**
    * **Isotonic calibration** → big logloss & Brier improvements
  * **XGBoost** (sparse one-hot): Test AUC ≈ **0.959**, PR-AUC ≈ **0.817**; isotonic-calibrated
* **Explainability:** SHAP global importance (e.g., `num_clicks`, `avg_time_gap`, `path_length`, `avg_cost`); map first/last campaign OHE back to IDs; aggregate positive SHAP to campaign credit.
* **Outputs:**

  * Models: `models/logreg_*`, `models/xgb_booster.json`, `models/pre_xgb_onehot.joblib`, `models/xgb_iso_calibrator.joblib`
  * **Attribution:** `bi_exports/model_based_attribution_shap.csv`

### 05 — Shapley Attribution on Journeys

* **Method:** Monte-Carlo Shapley per journey over touchpoint permutations (clicks-only fallback → all).
* **Sample run:** 5k converted journeys × 50 permutations; campaign shares computed.
* **Output:** `bi_exports/campaign_attribution_shapley.csv`

### Task 1.5 — Single Pipeline: Merge, Compare & ROI

* **What it does:**

  * Join **rules**, **model-SHAP**, optional **Shapley**, and **spend**
  * Compute **ROI** per method at **campaign** and **channel** level
  * Build **ROI heatmap**, **delta vs last-touch** (gainers/losers), and helper **channel mapping** draft
* **Outputs:**

  * `bi_exports/campaign_summary_all.csv`
  * `bi_exports/channel_summary_all.csv`
  * `bi_exports/channel_roi_heatmap.csv`
  * `bi_exports/compare_all_rules_vs_shap.csv`
  * `data/meta/campaign_channels.csv` (draft mapping helper)

### 06 — User-Level Features, Segmentation & Audience Exports

* **User features:** per-user aggregates (impr, clicks, spend, conversions, CTR, avg path, etc.) + **Top-K campaign mix** fractions.
* **Clustering:** Exploratory KMeans (pick k by silhouette), then **MiniBatchKMeans (k=7)** at full scale; sample silhouette ≈ **0.392**.
* **Human labels:** “High-value repeat converters”, “Single-campaign heavy (XXXX)”, “Mixed behavior”, etc.
* **Exports:**

  * `bi_exports/customer_clusters.csv`, `cluster_profiles.csv`
  * `bi_exports/customer_clusters_labeled.csv`, `cluster_profiles_labeled.csv`, `cluster_centroids_unscaled.csv`
  * `bi_exports/cluster_top_campaign_mix.csv`
  * **Audiences:** `bi_exports/user_cluster_membership.csv` and one **CSV per cluster** in `user_clusters_split/`

---

## Model Performance & QA

* **LogReg (calibrated):** Test AUC ≈ **0.873**; markedly improved logloss & Brier after isotonic.
* **XGBoost:** Test AUC ≈ **0.959**; **isotonic** calibration → much better probability quality (logloss ≈ 0.149).
* **Attribution integrity:**

  * Each journey’s credits sum to **1.0** per rule.
  * Rule totals equal **#converted journeys**.
* **Data integrity:**

  * Dedup journeys by (`uid`,`conversion_id`) before crediting.
  * Robust coercion of list columns; `-1` placeholders respected.

---

## BI Exports

* **Campaign ROI & planning:**

  * `campaign_attribution_performance.csv` (ROI/CPA by rule)
  * `campaign_attribution_tiers.csv` (quartiles, lift gaps, **Scale/Trim/Hold**)
  * `campaign_recommendations_with_assist.csv` (adds **assist vs closer**)
* **Comparisons & heatmaps:**

  * `campaign_summary_all.csv`, `channel_summary_all.csv`
  * `channel_roi_heatmap.csv`
  * `compare_all_rules_vs_shap.csv` (share deltas vs last-touch)
* **Model-based/ Shapley:**

  * `model_based_attribution_shap.csv`, `campaign_attribution_shapley.csv`
* **Segmentation/Audiences:**

  * `customer_clusters*.csv`, `cluster_profiles*.csv`, `user_cluster_membership.csv`, `user_clusters_split/*`

---

## How to Run

> Assumes Python ≥3.9, `pandas`, `numpy`, `pyarrow`, `scikit-learn`, `xgboost`, `shap`, `matplotlib`, `joblib`, `tqdm`.

1. **Run in order**:

   * `01_preprocess_eda` → `02_build_journeys` → `03_rules_attribution`
   * `04_model_based_attribution` → `05_shapley_attribution` → `task_1_5_compare`
   * `06_user_segmentation`
2. **Optional:** Provide/curate `data/meta/campaign_channels.csv` to enable channel rollups and friendlier reporting.
3. **Find outputs** in `artifacts/bi_exports/` and models in `artifacts/models/`.

---

## Parameters & Defaults

* **Rules:** `DECAY=0.5`, `CLICKS_ONLY=False`, `DEDUP=False`
* **LogReg OHE:** top-K categories per first/last campaign = **300**
* **XGB:** `max_depth=6`, `eta=0.05`, `subsample=0.8`, `colsample_bytree=0.8`, early stopping on val
* **Shapley:** sample **N_JOURNEYS=5000**, **N_PERM=50** (tunable)
* **Segmentation:** `TOPK=8` campaign mix features; exploratory `N_SAMPLE=100k`; final **k=7**
* **Random seeds:** `random_state=42` (reproducible splits and sampling)

---

## Assumptions, Checks & Limits

* **Revenue proxy:** Using conversions for ROI when revenue is not available (`ROI = conversions / spend`).
* **Placeholders:** `-1` = “no event/unknown”; these are handled or excluded by context.
* **Integrity guards:** Assertions on per-journey credit sums and rule totals.
* **Scale trade-offs:** Shapley uses Monte-Carlo; increase `N_JOURNEYS`/`N_PERM` for higher precision (linear runtime).

---

## Next Steps

* Add **revenue values** or **conversion weights** for true ROAS.
* Try **sequence models** (e.g., RNN/Transformer) for propensity and compare attribution.
* Add **recency** & **frequency** features to segmentation.
* Automate **dashboards** (e.g., in Looker/Metabase) on the BI exports.
* Build **budget reallocation simulator** using attributed ROI + constraints.

---
