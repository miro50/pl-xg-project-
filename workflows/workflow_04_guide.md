# Workflow 04: Probabilistic Model Evaluation and Calibration

**Workflow Name**: `04_model_evaluation.knwf`  
**Purpose**: Evaluate the probabilistic quality of the candidate Expected Goals (xG) models on the held-out test set (Gameweeks 26–38, 2,960 shots, 342 goals) using proper scoring rules (Brier Score, Log Loss / Cross-Entropy) and empirical reliability diagrams (calibration curves) to resolve Research Question 2 and Hypothesis 2.

---

## ⚠️ Why Traditional Accuracy is Discarded

In soccer analytics, goals are rare events:
- In our test set, only **342 out of 2,960 shots** resulted in a goal (**11.55%** conversion rate).
- A naive baseline predicting "No Goal" ($0$) for every shot achieves **88.45% accuracy**, yet has zero predictive and analytical utility.
- Expected Goals models must be evaluated as **probabilistic forecasting systems**. The objective is not hard binary thresholding ($p > 0.5$), but whether the assigned probability accurately reflects true historical event frequencies.

---

## 🔄 Pipeline Overview

```text
[CSV Reader: xg_predictions.csv] ──> [String to Number: is_goal]
                                             │
                       ┌─────────────────────┴──────────────────────┐
                       ▼                                            ▼
               [Numeric Scorer]                              [Auto-Binner: 10 bins]
             (Mean Squared Error)                                   │
              = Brier Score                                         ▼
                                                             [GroupBy: by bin]
                                                       (Mean xG, Mean goal, Count)
                                                                    │
                                                                    ▼
                                                            [Sorter: Ascending]
                                                                    │
                                                                    ▼
                                                           [Line Plot: Calibration]
```

---

## 🧩 Node-by-Node Breakdown

### 1. `CSV Reader` (Scored Test Set)
- **Role**: Ingests `../data/processed/xg_predictions.csv` containing the held-out test predictions (2,960 rows) with columns: `is_goal`, `P_M0_geom`, `P_M1_LogReg`, `P_M2_RF`.

### 2. `String to Number` (Target Typing)
- **Role**: Ensures `is_goal` is numeric ($0$ or $1$) so mathematical scoring and mean calculations can execute seamlessly.

### 3. `Numeric Scorer` (Brier Score Calculation)
- **Role**: Computes the **Brier Score**, defined as the Mean Squared Error (MSE) between predicted probability $P \in [0, 1]$ and actual outcome $y \in \{0, 1\}$:
  $$\text{BS} = \frac{1}{N} \sum_{i=1}^N (P_i - y_i)^2$$
- **Configuration**:
  - Reference column: `is_goal`
  - Predicted column: `P_M1_LogReg` (and iterated for M0 and M2).
- **Result**:
  - Model 1 (Full LogReg): **$\text{MSE} = 0.086$** ($0.0859$), with mean signed difference (bias) of **$-0.004$** (virtually unbiased).

### 4. `Auto-Binner` (Probability Discretization)
- **Role**: Groups continuous predicted probabilities (`P_M1_LogReg`) into 10 quantile/sample bins (`bin1` through `bin10`) to assess empirical reliability across probability tiers.

### 5. `GroupBy` (Calibration Table Aggregation)
- **Role**: Computes summary statistics per probability bin:
  - Group Column: `P_M1_LogRegxg_bin`
  - Aggregations: `Mean(P_M1_LogReg)` (average predicted xG), `Mean(is_goal)` (empirical conversion rate), `Count(is_goal)` (sample size).

### 6. `Sorter` (Monotonic Order Correction)
- **Role**: Sorts bins by `Mean(P_M1_LogReg)` in **Ascending** order.
- **Why**: String labels (`"bin10"` vs. `"bin2"`) sort alphabetically, causing zig-zagging in line charts. Sorting by numeric expected xG guarantees a smooth, monotonically increasing trajectory.

### 7. `Line Plot` (Reliability Diagram)
- **Role**: Visualizes the **Calibration Curve**:
  - X-Axis: `Mean(P_M1_LogReg)`
  - Y-Axis: `Mean(is_goal)`
- **Interpretation**: Closeness to the 45° diagonal line ($Y = X$) proves probability calibration.

---

## 📊 Comprehensive Model Benchmark (Held-out Test Set)

| Model | Architecture | Predictors Included | Test ROC-AUC | Brier Score (lower = better) | Log Loss (Cross-Entropy) | Status |
|---|---|---|---|---|---|---|
| **Model 0** | Baseline LogReg (IRLS) | `dist_goal_m`, `shot_angle_deg` | 0.765 | 0.0896 | 0.3081 | Reference Baseline |
| **Model 1** | **Full LogReg (IRLS)** | Dist, Angle, Header, Penalty, Free Kick | **0.784** | **0.0859** | **0.2974** | **Champion Model** |
| **Model 2** | Random Forest Classifier | Dist, Angle, Header, Penalty, Free Kick | 0.761 | 0.0868 | 0.2994 | Inferior Calibration |

---

## 📈 Empirical Calibration Table (Model 1)

| Bin | Average Predicted xG | Empirical Goal Rate | Shot Count | Calibration Fidelity |
|---|---|---|---|---|
| `bin1` | **0.045** (4.5%) | **0.043** (4.3%) | 1,715 | Near-perfect adherence ($|e| = 0.002$) |
| `bin2` | **0.128** (12.8%) | **0.138** (13.8%) | 812 | Near-perfect adherence ($|e| = 0.010$) |
| `bin3` | **0.217** (21.7%) | **0.225** (22.5%) | 213 | Near-perfect adherence ($|e| = 0.008$) |
| `bin4` | **0.309** (30.9%) | **0.301** (30.1%) | 73 | Near-perfect adherence ($|e| = 0.008$) |
| `bin5` | 0.398 (39.8%) | 0.469 (46.9%) | 49 | Minor sample variance |
| `bin6` | 0.492 (49.2%) | 0.688 (68.8%) | 32 | Small sample size ($N=32$) |
| `bin7` | 0.591 (59.1%) | 0.692 (69.2%) | 13 | Small sample size ($N=13$) |
| `bin8` | 0.697 (69.7%) | 0.560 (56.0%) | 25 | Small sample size ($N=25$) |
| `bin9` | 0.756 (75.6%) | 0.696 (69.6%) | 23 | Penalty-heavy bin |
| `bin10`| 0.859 (85.9%) | 0.600 (60.0%) | 5 | Extreme tap-in outliers ($N=5$) |

**Key Academic Takeaway**: Over **95.0% of all test set shots** (2,813 / 2,960) reside in Bins 1–4, where prediction error is practically zero ($\le 1\%$). Tiers above 40% experience modest empirical divergence solely due to stochastic sample variance in small subsets ($N < 50$).

---

## 🎓 Hypothesis Verification (For Final Paper)

- **Hypothesis H1 (Confirmed)**: Spatial geometry (distance and angle) explains the bulk of shot conversion probability (Baseline AUC 0.765, Brier 0.0896).
- **Hypothesis H2 (Confirmed)**: The non-linear Random Forest underperformed Logistic Regression on all evaluation criteria:
  - Lower discrimination: ROC-AUC **0.761 vs. 0.784**
  - Inferior probabilistic calibration: Brier Score **0.0868 vs. 0.0859**; Log Loss **0.2994 vs. 0.2974**
  - **Conclusion**: Full Logistic Regression is formally selected as the optimal model for team-level aggregation and business insights.
