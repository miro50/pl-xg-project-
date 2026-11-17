# Project Plan & Roadmap (CRISP-DM)

**Course**: Project 3, Football Analytics — Jönköping University  
**Team**: Group of 6  
**Final Submission**: 14 December 2026, 23:59 CET  
**Final Presentations**: 17–18 December 2026

---

## 📅 Timeline & Milestone Schedule

| Week / Milestone | Target Date | CRISP-DM Phase | Key Deliverables & Agenda |
|---|---|---|---|
| **M1: Kick-off & Alignment** | 17–22 Nov | Business & Data Understanding | Git repo setup, project brief, data loading (643,150 events), initial reconciliation. |
| **Meeting 1 (Mandatory)** | **23 Nov (Mon)** | Data Understanding Gate | Review shot filter logic, goal counts vs. `matches.csv`, agree on feature definitions. |
| **M2: Data Prep & Geometry** | 24–29 Nov | Data Preparation | `shots_clean.csv`, distance & angle calculation, train/test split (GW 1–25 / 26–38). |
| **Meeting 2 (Mandatory)** | *Check Canvas* (~30 Nov) | Data Preparation Gate | Validate feature distributions, verify no leakage, inspect multicollinearity. |
| **M3: Modeling & Calibration** | 01–06 Dec | Modeling & Evaluation | Baseline model, Logistic Regression, Random Forest, Brier/Log-loss calculation. |
| **Meeting 3 (Mandatory)** | *Check Canvas* (~07 Dec) | Modeling & Evaluation Gate | Review ROC curves, calibration curves, and feature importance. |
| **M4: Business Insights & Ext Data** | 08–11 Dec | Deployment / Insights | Join external league table & odds, calculate team xG vs. points residuals. |
| **M5: Report & Rehearsal** | 12–14 Dec | Documentation & Review | Final academic report compilation, slide deck creation, peer review. |
| **Final Submission** | **14 Dec, 23:59** | Project Hand-in | Code, workflows, report (PDF), documentation submitted on Canvas / GitHub. |
| **Final Presentations** | **17–18 Dec** | Presentation | Group presentation and defense (mandatory attendance). |

---

## 🔄 CRISP-DM Work Breakdown Structure

### 1. Business Understanding
- Clarify goal: evaluate if chance quality (xG) explains league points better than goals.
- Operationalize RQs (RQ1–RQ4) and testable hypotheses (H1–H4).
- Define evaluation criteria: probabilistic fidelity (Brier score, Log Loss) over raw classification accuracy.

### 2. Data Understanding
- Load raw event files: verify row count (`643,150`).
- Explore shot distribution across `eventId 10` and `eventId 3` (subEvents 33 and 35).
- Audit goal reconciliation against `matches.csv` full-time scores.

### 3. Data Preparation
- Filter shots and create clean binary targets (`is_goal`).
- Feature Engineering:
  - Metric conversion ($x \times 1.05$, $y \times 0.68$).
  - Euclidean distance to goal center $(105, 34)$.
  - Subtended angle between posts at $y \in [30.34, 37.66]$.
  - Body part flags (left foot `401`, right foot `402`, head/body `403`).
  - Contextual flags (penalty `35`, free-kick shot `33`, counter-attack `1901`).
- Temporal train/test partitioning by Gameweek (GW 1–25 vs. GW 26–38).

### 4. Modeling
- **Model 0 (Baseline)**: Univariate or location-only Logistic Regression (distance + angle).
- **Model 1**: Multivariate Logistic Regression (all pre-shot predictors).
- **Model 2**: Non-linear Random Forest Classifier (optimized tree depth, leaf size).

### 5. Evaluation
- Compare models across ROC-AUC, Brier Score, and Log Loss.
- Construct Calibration Curves (reliability diagrams) across deciles of predicted probability.
- Test Hypothesis H1 and H2.

### 6. Deployment & Insights (Business Interpretation)
- Aggregate xG by team and compare with actual goals scored and conceded.
- Ingest external final league table; compute correlation between points and xG differential vs. goal differential.
- Residual analysis: identify luck vs. finishing efficiency across teams (H3, H4).
- Synthesize actionable conclusions for the final written report and slide deck.
