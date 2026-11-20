# Workflow 03: xG Modeling and Evaluation

**Workflow Name**: `03_xg_modeling_and_evaluation.knwf`  
**Purpose**: Load the engineered shot dataset, apply the temporal train/test split, train three shot-level Expected Goals (xG) models of increasing complexity (geometric baseline, full Logistic Regression, Random Forest), and compare their discriminative power on the held-out test set via ROC curves and AUC.

---

## 🔄 Pipeline Overview

```text
[CSV Reader: shots_features.csv] ──> [Number To String: is_goal] ──> [Row Splitter: is_train = 1]
                                                                          │
                          ┌───────────────────────────────────────────────┤ (port 1 = train, port 2 = test)
                          │                                               │
              ┌───────────┼───────────────────────────┐                   │
              ▼           ▼                           ▼                   │
      [LogReg Learner] [LogReg Learner]      [Random Forest Learner]      │
        Model 0          Model 1                 Model 2                  │
              │           │                           │                   │
              ▼           ▼                           ▼                   ▼
      [LogReg Predictor] [LogReg Predictor]  [RF Predictor]  <── test set (port 2)
              │           │                           │
              ▼           ▼                           ▼
        [ROC Curve]   [ROC Curve]               [ROC Curve]       (individual AUC checks)
              │           │                           │
              ▼           ▼                           ▼
       [Column Filter + Column Renamer] on each branch
              └───────────┬───────────────────────────┘
                          ▼
                   [Column Appender]
                          │
                          ▼
              [ROC Curve: 3-model comparison]
```

---

## 🧩 Node-by-Node Breakdown

### 1. `CSV Reader` (Engineered Shots)
- **Role**: Reads `../data/processed/shots_features.csv`, the output of Workflow 02.
- **Output**: **8,881 rows** with raw event fields, shot flags (`is_header`, `is_penalty`, `is_free_kick`, `is_left_foot`, `is_right_foot`), `gameweek`, pitch coordinates in meters (`x_m`, `y_m`), the geometric features `dist_goal_m` and `shot_angle_deg`, and the split flag `is_train`.

### 2. `Number To String` (Target Typing)
- **Role**: Converts only `is_goal` from Integer to String (`"0"` / `"1"`).
- **Why**: KNIME classification learners require a **nominal** target column. The conversion is done *before* the split so that train and test sets share the same column type.

### 3. `Row Splitter` (Temporal Split)
- **Role**: Splits the table on the `is_train` flag, preserving chronological order (no random shuffling, no leakage from future matches).
- **Configuration**: Include rows by attribute value, column `is_train`, value `1`.
- **Output**:
  - Port 1 (**train**): Gameweeks 1–25, **5,921 shots**.
  - Port 2 (**test**): Gameweeks 26–38, **2,960 shots**.

---

## 🤖 Models

All learners use `is_goal` as target. The positive class is `1`, and the reference category for the logistic models is `0`, so coefficients describe the effect on the probability of scoring.

### Model 0: Geometric Baseline (`Logistic Regression Learner` + `Predictor`)
- **Features**: `dist_goal_m`, `shot_angle_deg` only.
- **Solver**: **Iteratively Reweighted Least Squares (IRLS)**.
- **Role**: Reference point. Any extra information added by later models is measured against it.
- **Test AUC**: **0.765**.

### Model 1: Full Logistic Regression (`Logistic Regression Learner` + `Predictor`)
- **Features**: `dist_goal_m`, `shot_angle_deg`, `is_header`, `is_penalty`, `is_free_kick`.
- **Solver**: IRLS.
- **Why `is_left_foot` / `is_right_foot` are excluded**: together with `is_header` the three dummies are almost mutually exclusive and sum to roughly 1 for every shot, which creates multicollinearity and unstable coefficients.
- **Test AUC**: **0.784**.

| Variable | Coeff. | Std. Err. | z-score | P>\|z\| | Interpretation |
|---|---|---|---|---|---|
| `dist_goal_m` | -0.115 | 0.012 | -9.517 | 0.000 | Each extra meter lowers the odds of a goal by about 11% (e^-0.115 ≈ 0.89) |
| `shot_angle_deg` | 0.022 | 0.004 | 5.501 | 0.000 | Each extra degree of visible goal angle raises the odds by about 2% |
| `is_header` | -0.839 | 0.124 | -6.793 | 0.000 | Headers have odds about 0.43× those of foot shots at equal position |
| `is_penalty` | 2.325 | 0.317 | 7.324 | 0.000 | Penalties have odds about 10× those of open-play shots |
| `is_free_kick` | 0.617 | 0.331 | 1.864 | 0.062 | Positive but not significant at the 5% level |
| Constant | -0.855 | 0.279 | -3.068 | 0.002 | Intercept |

### Model 2: Random Forest (`Random Forest Learner` + `Predictor`)
- **Features**: same five as Model 1.
- **Ensemble configuration**: 100 trees, maximum depth 8, minimum child node size 30.
- **Split criterion**: _to be confirmed (see author note)_.
- **Predictor**: *Append individual class probabilities* enabled, soft voting enabled.
- **Test AUC**: **0.761**.
- **Debugging note**: a first run returned an AUC of only 0.582 with a near-linear ROC curve. With ~11% positives and leaves of at least 30 shots, hard majority voting makes almost every tree vote `0`, so `P(is_goal=1)` collapses to very few distinct values. KNIME's own warning ("the tree ensemble does not contain the target distributions; soft voting will have the same results as hard voting") pointed to the learner not storing leaf distributions. After fixing the learner configuration the AUC moved to the expected range.

### Debugging note on Model 0 (solver choice)
The first baseline run used the **Stochastic Average Gradient (SAG)** solver. Because `shot_angle_deg` (up to ~147) and `dist_goal_m` (up to ~81) are not scaled, SAG did not converge: both coefficients came out positive and probabilities saturated at exactly 1.0 for close shots. Switching to IRLS fixed the signs (distance negative, angle positive) and removed the saturation. A sanity check on the data confirmed that goals are closer (mean 12.3 m vs 19.4 m) and have wider angles (mean 38.0° vs 22.2°) than non-goals.

---

## 📈 Model Comparison

### 4. `Column Filter` + `Column Renamer` (per branch)
- **Role**: Keeps only the goal-probability column of each Predictor and gives it a unique name, so the three branches do not collide when merged.
- **Resulting columns**: `P_M0_geom`, `P_M1_LogReg`, `P_M2_RF` (plus `is_goal` from the first branch only).

### 5. `Column Appender`
- **Role**: Places the three probability columns side by side.
- **Why it is safe**: all three Predictors score the same 2,960 test rows in the same order, so RowIDs match.
- **Output**: 2,960 rows × 4 columns (`is_goal`, `P_M0_geom`, `P_M1_LogReg`, `P_M2_RF`). This table is also the input for the evaluation in Workflow 04 (Brier Score, Log Loss, calibration).

### 6. `ROC Curve` (3-model comparison)
- **Configuration**: target `is_goal`, positive class `1`, prediction columns `P_M0_geom`, `P_M1_LogReg`, `P_M2_RF`.

| Model | Test AUC |
|---|---|
| Model 0: Geometric baseline (LogReg) | 0.765 |
| Model 1: Full Logistic Regression | **0.784** |
| Model 2: Random Forest | 0.761 |

---

## 📊 Findings (For Final Report)

- **H1 supported**: distance and visible angle alone reach AUC 0.765. Shot type (header, penalty, free kick) adds only about +0.019, so geometry explains most of the scoring probability.
- **H2 supported**: the non-linear Random Forest does not improve on the Logistic Regression (0.761 vs 0.784). The logistic model is preferred for its simplicity and interpretable coefficients; since AUC differences are small, **probability calibration** (Workflow 04) becomes the deciding criterion.
- **Caveats**: only 27 penalties are in the test set and the free-kick effect is not significant (p = 0.062), so those two coefficients carry more uncertainty than distance and angle.

---

## ➡️ Next Step

Workflow 04 evaluates the probabilistic quality of the three models: **Brier Score**, **Log Loss** (Accuracy is uninformative with an 11% goal rate) and a **calibration curve** (reliability diagram).
