# Beyond the Scoreline: An Expected Goals Model for the 2017/18 Premier League

Course Project — **Project 3: Football Analytics**  
Data Science Course, Jönköping University (Group of 6)  
Framework: **CRISP-DM** | Tool: **KNIME Analytics Platform**

---

## 📌 Executive Summary

Football is a notoriously low-scoring game subject to high single-match variance. Actual goals scored often mask the underlying quality of chances created and conceded. 

This project develops an **Expected Goals (xG)** model for the entire **2017/18 English Premier League** season using high-resolution event data from Wyscout (~643k events). Following the **CRISP-DM** methodology in **KNIME**, we evaluate whether chance quality (xG) explains the final league standings better than actual goals, identify teams that systematically over- or under-performed their expected output, and integrate external data sources (official league table and bookmaker market odds) to benchmark predictive power.

---

## 🎯 Research Questions & Hypotheses

### Research Questions
1. **RQ1 (Shot Factors)**: How does scoring probability depend on shot location and type (distance to goal, visual angle, body part, open play vs. set piece vs. penalty)?
2. **RQ2 (Model Calibration)**: Which model family (logistic regression vs. random forest) delivers superior probability calibration and reliability on football shots?
3. **RQ3 (Points vs. xG)**: Does aggregated team xG explain final league points better than actual goals scored?
4. **RQ4 (Performance Variance)**: Which teams experienced significant divergence between actual goals and expected goals, and is this divergence attributable to genuine finishing skill or stochastic variance?

### Hypotheses
- **H1 (Geometry Dominance)**: Distance and shooting angle are the primary predictors of goal probability; contextual factors provide marginal refinement.
- **H2 (Calibration over Complexity)**: Non-linear models (Random Forest) provide only marginal gains in discrimination (ROC-AUC) over Logistic Regression, while proper probability calibration (Brier score / Log Loss) is far more critical.
- **H3 (Underlying Quality)**: Cumulative team xG (and xG differential) explains final league points with higher fidelity and lower noise than raw goal differential.
- **H4 (Variance in Finishing)**: Divergences between actual goals and xG across a 38-game season largely reflect finishing luck and goalkeeper performance rather than repeatable elite conversion.

---

## 🗂️ Repository Structure

```text
pl-xg-project/
├── README.md              ← Project overview, research design, and instructions (in English)
├── data/
│   ├── raw/               ← Original Wyscout dataset (events/, matches.csv, players.csv, etc.)
│   │   └── README_data.md ← Renamed dataset documentation from Pappalardo et al.
│   └── processed/         ← Pipeline outputs (shots_clean.csv, shots_features.csv, xg_predictions.csv)
├── workflows/             ← KNIME Analytics Platform workflows (.knwf)
├── docs/                  ← Project governance and methodology (CRISP-DM)
│   ├── brief.md           ← Complete project brief, traps to handle, and research scope
│   ├── project_plan.md    ← CRISP-DM phases, weekly meeting milestones, and deliverables
│   ├── data_dictionary.md ← Variable specifications, Wyscout tags, and geometric formulas
│   └── decision_log.md    ← Log of methodological and modeling decisions
├── report/                ← Final academic report draft, presentation slides, and figures
└── .gitignore             ← Clean exclusions for KNIME temp files, OS artifacts, and caches
```

---

## ⚠️ Critical Domain Traps & Modeling Guidelines

1. **Shot Identification**: Shots are **not** only `eventId == 10` (subEventId 100). Penalties (`subEventId 35`) and direct free-kick shots (`subEventId 33`) reside under `eventId == 3` (Free Kick). All three must be extracted.
2. **Goal Definition (`tag 101`)**: Tag `101` marks a goal, but Wyscout also tags goalkeeper `Save attempt` events with `101` (representing a goal conceded). Goals must strictly be filtered from shot events.
3. **Own Goals (`tag 102`)**: Recorded on defensive actions. Must be excluded from the offensive xG training set and retained only for score reconciliation.
4. **Data Leakage Prevention**: Never include post-shot outcome tags as predictive features (e.g., tags `1201–1223` for goal mouth placement, or `1801/1802` for shot accuracy).
5. **Exact Tag Matching**: Tags are space-separated strings. Matching must use full word boundaries (`(.* )?101( .*)?`) to avoid false positives (e.g. tag `1101`).
6. **Split Strategy**: Chronological split by **Gameweek** (Train: GW 1–25; Test: GW 26–38) to respect temporal integrity, avoiding standard random row-based splitting.
7. **Evaluation Metrics**: Standard classification accuracy is misleading due to severe class imbalance (~10–11% base conversion rate). Primary metrics: **Log Loss**, **Brier Score**, **ROC-AUC**, and **Calibration Curves**.

---

## 📊 External Data Sources

In compliance with project requirements, the internal Wyscout event dataset is complemented by:
1. **Official 2017/18 Premier League Final Table**: Used for team-level aggregation, residual analysis, and point correlation.
2. **Bookmaker Odds (football-data.co.uk)**: Pre-match closing odds used as an external market benchmark for expected match performance.

---

## 📖 Citation

If using this repository or derivative works, cite the underlying event dataset:
> Pappalardo, L., Cintia, P., Rossi, A. et al. *A public data set of spatio-temporal match events in soccer competitions*. **Sci Data 6**, 236 (2019). [https://doi.org/10.1038/s41597-019-0247-7](https://doi.org/10.1038/s41597-019-0247-7) (CC BY 4.0).

---

## 👥 Project Team (Group of 6)

| Team Member | Core Focus Area (CRISP-DM) | GitHub / Canvas |
|---|---|---|
| *Student 1* | Business & Data Understanding, Event Extraction | - |
| *Student 2* | Data Preparation & Feature Engineering (Geometry) | - |
| *Student 3* | Baseline & Logistic Regression Modeling | - |
| *Student 4* | Random Forest Modeling & Hyperparameter Tuning | - |
| *Student 5* | Model Evaluation, Calibration & Metrics | - |
| *Student 6* | Team Aggregation, External Data Join & Final Report | - |
