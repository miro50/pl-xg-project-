# Handover Package & Blueprint for the Final Academic Report

**Project Title**: *Beyond the Scoreline: An Expected Goals (xG) Probabilistic Framework for the 2017/18 Premier League*  
**Course**: Project 3 — Football Analytics (Data Science Course, Jönköping University)  
**Methodological Framework**: CRISP-DM (Cross-Industry Standard Process for Data Mining)  
**Authors**: Group of 6 Students  
**Primary Deliverables**: KNIME Analytics Platform Workflows (`workflows/*.knwf`), Processed Data (`data/processed/`), Academic Report (`report/`), Presentation Slides (`presentation/`).

---

## 📌 Executive Summary & Quick Reference for the Writer

This document provides everything the report author needs: exact research questions, verified hypotheses, methodology, mathematical equations, data reconciliation anomalies, full tables, and four publication-ready high-resolution figures.

### Core Hypotheses & Verified Empirical Outcomes

| Hypothesis | Theoretical Expectation | Empirical Result in KNIME | Outcome |
|---|---|---|:---:|
| **H1: Dominance of Spatial Geometry** | Distance and visual goal angle explain the vast majority of goal variance; contextual factors add marginal value. | Model 0 (Distance + Angle) achieves Test AUC **0.765**. Adding foot, header, and set-piece flags increases AUC to **0.784** (+0.019 gain). | **CONFIRMED** |
| **H2: Non-Linear Models & Calibration** | Random Forest will not substantially improve discrimination over Logistic Regression; probability calibration is more important than accuracy. | Random Forest achieves Test AUC **0.761** (lower than LogReg 0.784) and higher Brier Score (**0.0868** vs **0.0859** for LogReg). LogReg is superiorly calibrated. | **CONFIRMED** |
| **H3: Expected Goals vs. Actual Table** | Season-long cumulative Expected Goal Difference ($xGD$) explains league points significantly better than raw goal variance ($R^2 > 80\%$). | Pearson correlation $r(\text{Pts}, \text{xGD}) = \mathbf{0.903}$ ($R^2 = \mathbf{81.5\%}$, $p < 0.001$, $df = 18$). | **CONFIRMED** |
| **H4: Residuals as Performance Drivers** | Divergences between actual goal difference ($GD$) and $xGD$ isolate finishing quality and goalkeeping impact. | Manchester United (+26.9 residual) driven by De Gea (+16.6 goals saved); Burnley (+11.5 residual) driven by low block/Pope (+16.0 goals saved); Palace (-14.8 residual) driven by Benteke slump. | **CONFIRMED** |
| **External Benchmark: Betting Market Odds** | External consensus closing odds from `football-data.co.uk` validate the model's underlying team ratings. | Pearson correlation $r(\text{xGD}, \text{market\_xPts}) = \mathbf{0.944}$ ($R^2 = \mathbf{89.1\%}$). The market projected Burnley at 38.9 pts (+15.1 surplus) and Southampton at 51.6 pts (-15.6 deficit). | **VALIDATED** |

---

## 📑 Recommended Report Structure (CRISP-DM Blueprint)

We recommend structuring the paper into **8 standard academic sections**:

```text
1. Abstract (Executive Summary)
2. Introduction & Business Understanding
3. Data Understanding & Quality Reconciliation
4. Data Preparation & Feature Engineering
5. Predictive Modeling & Probabilistic Calibration
6. Business Insights & Standings Analysis
7. External Market Benchmark (Bookmaker Closing Odds)
8. Discussion, Practical Implications & Limitations
References (APA / IEEE)
```

---

## 📝 Section-by-Section Writing Blueprint

### Section 1: Abstract (~200 words)
- **Draft provided for the writer**:
  > *"In professional association football, match outcomes are heavily distorted by the low-scoring nature of the game, rendering raw scorelines noisy estimators of true team performance. This study develops a fully calibrated Expected Goals (xG) framework applied to the 2017/18 English Premier League using granular spatio-temporal event data (643,150 events across 380 matches) from Wyscout. Following the CRISP-DM methodology, we extract 8,881 open-play shots, penalties, and direct free kicks, engineering metric spatial coordinates and subtended goal angles. We train and evaluate candidate probabilistic models on a chronological split (Gameweeks 1–25 train, 26–38 test). Iteratively Reweighted Least Squares (IRLS) Logistic Regression outperforms Random Forest across discrimination (ROC-AUC 0.784 vs 0.761) and calibration (Brier Score 0.0859 vs 0.0868; Log Loss 0.2974 vs 0.2994). Aggregating cumulative xG across all 20 clubs demonstrates that Expected Goal Difference (xGD) explains 81.5% of variance in final league points (r = 0.903, p < 0.001). Performance residual decomposition reveals extreme outliers: Manchester United (+26.9 net residual) and Burnley (+11.5) over-performed due to elite shot-stopping (+16.6 and +16.0 goals prevented), while Crystal Palace (-14.8) and Southampton (-13.3) suffered from severe penalty-box inefficiency. Finally, benchmarking against pre-match closing odds from football-data.co.uk demonstrates an 89.1% alignment (r = 0.944) with global betting market consensus, confirming xG as an indispensable tool for recruitment, tactical evaluation, and sports analytics."*

---

### Section 2: Introduction & Business Understanding (CRISP-DM Phase 1)
- **Key Concepts to Explain**:
  - Association football is a stochastic, low-scoring invasion sport where average goals per match hover between 2.6 and 2.8.
  - A team can outplay an opponent, create superior scoring opportunities, and lose $0\text{--}1$ due to a deflected attempt or refereeing variance.
  - Raw goals and table points are "lagging indicators" with high short-term variance.
  - **Expected Goals (xG)** acts as a "leading indicator" by measuring the underlying probabilistic quality of every goal-scoring chance based on historical conversion rates.
- **The 4 Research Questions (RQ)**:
  1. *RQ1*: To what extent do shot location (distance, angle) and shot context (body part, set-piece origin) influence the probability of a shot resulting in a goal?
  2. *RQ2*: Do non-linear machine learning architectures (Random Forest) provide meaningful predictive improvements over generalized linear models (Logistic Regression), and how do they compare in probabilistic calibration?
  3. *RQ3*: Does team-level Expected Goal Difference ($xGD$) explain final league standings and accumulated points better than actual goal difference ($GD$)?
  4. *RQ4*: What actionable tactical insights can be extracted by decomposing team-level residuals into finishing efficiency and goalkeeping shot prevention?

---

### Section 3: Data Understanding & Reconciliation (CRISP-DM Phase 2)
- **Data Source Citation**:
  - Wyscout public spatio-temporal match event dataset:  
    *Pappalardo et al. (2019), "A public data set of spatio-temporal match events in soccer competitions", Scientific Data 6, 236.* Sourced under CC BY 4.0.
- **Data Volume**: 380 matches, 20 teams, 643,150 raw on-ball events.
- **Shot Extraction Logic (`01_shot_extraction_and_reconciliation.knwf`)**:
  - Regular shots: `eventId == 10` (subEventId 100).
  - Penalties: `eventId == 3` with `subEventId == 35`.
  - Direct free-kick shots: `eventId == 3` with `subEventId == 33`.
  - **Total extracted shots**: **8,881**.
- **Target Variable (`is_goal`) & Tag Extraction**:
  - Regex tag matching: `(.* )?101( .*)?` (ensures 101 is not confused with 1101 or 2101).
  - **Goal counts**: **988 goals** (11.12% conversion rate) and **7,893 non-goals**.
- **Data Quality Reconciliation (Crucial for Top Marks!)**:
  - Official Premier League recorded goals: **1,018**.
  - Shot goals extracted: **988**.
  - Difference explained:
    1. **29 Own Goals** (recorded on duel/touch events with `tag 102`, not shot events).
    2. **1 Missing Event Anomaly** in Match `2499781` (Chelsea 0–1 Manchester City, 30 Sept 2017): Kevin De Bruyne's winning goal at 66'44" was tagged with `101` on Thibaut Courtois's goalkeeper *Save attempt* event, but the attacking shot event was omitted from the raw Wyscout feed.
  - Adding $988 + 29 + 1 = 1,018$ achieves **100.0% perfect reconciliation** against official league records.

---

### Section 4: Data Preparation & Feature Engineering (CRISP-DM Phase 3)
- **Coordinate Transformation (`02_feature_engineering.knwf`)**:
  - Raw coordinates are normalized percentages $[0, 100]$.
  - Standard Premier League pitch dimensions: $105 \times 68\text{ meters}$.
  $$x_{\text{m}} = x_{\text{start}} \times 1.05, \qquad y_{\text{m}} = y_{\text{start}} \times 0.68$$
- **Euclidean Distance to Goal Center $(105, 34)$**:
  $$\text{dist\_goal\_m} = \sqrt{(105 - x_{\text{m}})^2 + (34 - y_{\text{m}})^2}$$
- **Subtended Goal Angle (Visual Angle)**:
  - Goal posts are located at $y_1 = 34 - 3.66 = 30.34\text{ m}$ and $y_2 = 34 + 3.66 = 37.66\text{ m}$.
  $$\theta = \left| \arctan\left(\frac{37.66 - y_{\text{m}}}{105.001 - x_{\text{m}}}\right) - \arctan\left(\frac{30.34 - y_{\text{m}}}{105.001 - x_{\text{m}}}\right) \right| \times \frac{180}{\pi}$$
  *(Note: $+0.001\text{ m}$ is a numerical stabilizer preventing division by zero on the goal line).*
- **Chronological Data Partitioning**:
  - **No random train/test split**: In sports analytics, random splitting causes temporal data leakage.
  - **Chronological split**:
    - **Training Set**: Gameweeks 1–25 (5,921 shots, 646 goals, 10.91% conversion).
    - **Test Set**: Gameweeks 26–38 (2,960 shots, 342 goals, 11.55% conversion).

---

### Section 5: Predictive Modeling & Probabilistic Calibration (CRISP-DM Phase 4)
- **Candidate Models**:
  - **Model 0 (Baseline Geometric)**: Logistic Regression on `dist_goal_m` and `shot_angle_deg`.
  - **Model 1 (Champion Full Logistic Regression)**: `dist_goal_m`, `shot_angle_deg`, `is_header`, `is_penalty`, `is_free_kick` (IRLS solver).
  - **Model 2 (Random Forest)**: 100 trees, max depth 8, min child size 30, soft probabilistic voting.
- **Model Comparison Metrics (Held-out Test Set, N = 2,960)**:

| Metric | Model 0 (Spatial Baseline) | Model 1 (Full Logistic Regression) | Model 2 (Random Forest) | Superiority / Meaning |
|---|:---:|:---:|:---:|---|
| **ROC-AUC (Discrimination)** | 0.765 | **0.784** | 0.761 | Model 1 achieves best class separation. |
| **Brier Score (MSE)** | 0.0896 | **0.0859** | 0.0868 | Model 1 minimizes squared probability error. |
| **Log Loss (Cross-Entropy)** | 0.3081 | **0.2974** | 0.2994 | Model 1 minimizes negative log-likelihood. |
| **Calibration Quality** | Good | **Excellent (Diagonal)** | Slight overconfidence | Model 1 matches empirical frequency across all deciles. |

- **Why Accuracy is Discarded**:
  - Goals represent only **11.55%** of test shots. A naive majority classifier predicting 0 for all shots achieves **88.45% accuracy** with zero predictive utility. Brier score and calibration curves are the proper scoring rules.
- **Figures to Reference**:
  - **`figures/fig1_roc_comparison.png`**: Multi-curve ROC comparison confirming H1 and H2.
  - **`figures/fig2_calibration_curve.png`**: 10-decile reliability diagram demonstrating near-perfect calibration of Model 1 along the 45-degree diagonal.

---

### Section 6: Business Insights & Team Aggregation (CRISP-DM Phase 5)
- **Full Premier League 2017/18 Standings & Expected Residual Table**:

| Pos | Team | Pts | GF | xG_for | GA | xG_against | GD | xGD | Finishing Diff | Defending Diff | Net Residual |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | **Manchester City** | 100 | 106 | 77.0 | 27 | 24.3 | +79 | +52.6 | +29.0 | -2.7 | **+26.4** |
| 2 | **Manchester United**| 81 | 68 | 57.7 | 28 | 44.6 | +40 | +13.1 | +10.3 | **+16.6** | **+26.9** |
| 3 | **Tottenham Hotspur**| 77 | 74 | 64.8 | 36 | 37.3 | +38 | +27.5 | +9.2 | +1.3 | **+10.5** |
| 4 | **Liverpool** | 75 | 84 | 66.0 | 38 | 29.9 | +46 | +36.0 | +18.0 | -8.1 | **+10.0** |
| 5 | **Chelsea** | 70 | 62 | 56.9 | 38 | 37.2 | +24 | +19.7 | +5.1 | -0.8 | **+4.3** |
| 6 | **Arsenal** | 63 | 74 | 65.7 | 51 | 44.7 | +23 | +21.0 | +8.3 | -6.3 | **+2.0** |
| 7 | **Burnley** | 54 | 36 | 40.6 | 39 | 55.0 | -3 | -14.5 | -4.6 | **+16.0** | **+11.5** |
| 8 | **Everton** | 49 | 44 | 40.9 | 58 | 53.9 | -14 | -13.0 | +3.1 | -4.1 | **-1.0** |
| 9 | **Leicester City** | 47 | 56 | 44.2 | 60 | 49.4 | -4 | -5.2 | +11.8 | -10.6 | **+1.2** |
| 10| **Newcastle United** | 44 | 39 | 45.8 | 47 | 56.6 | -8 | -10.8 | -6.8 | +9.6 | **+2.8** |
| 11| **Crystal Palace** | 44 | 45 | 52.6 | 55 | 47.8 | -10 | **+4.8** | -7.6 | -7.2 | **-14.8** |
| 12| **AFC Bournemouth** | 44 | 45 | 45.1 | 61 | 62.4 | -16 | -17.3 | -0.1 | +1.4 | **+1.3** |
| 13| **West Ham United** | 42 | 48 | 42.3 | 68 | 57.8 | -20 | -15.5 | +5.7 | -10.2 | **-4.5** |
| 14| **Watford** | 41 | 44 | 46.8 | 64 | 51.2 | -20 | -4.3 | -2.8 | -12.8 | **-15.7** |
| 15| **Brighton** | 40 | 34 | 39.7 | 54 | 54.8 | -20 | -15.0 | -5.7 | +0.8 | **-5.0** |
| 16| **Huddersfield Town**| 37 | 28 | 33.1 | 58 | 52.1 | -30 | -19.0 | -5.1 | -5.9 | **-11.0** |
| 17| **Southampton** | 36 | 37 | 44.6 | 56 | 50.3 | -19 | -5.7 | -7.6 | -5.7 | **-13.3** |
| 18| **Swansea City** | 33 | 28 | 34.1 | 56 | 58.4 | -28 | -24.3 | -6.1 | +2.4 | **-3.7** |
| 19| **Stoke City** | 33 | 35 | 39.3 | 68 | 61.9 | -33 | -22.6 | -4.3 | -6.1 | **-10.4** |
| 20| **West Brom** | 31 | 31 | 39.9 | 56 | 47.6 | -25 | -7.7 | -8.9 | -8.4 | **-17.3** |

- **Correlation Matrix**:
  - $r(\text{Pts}, \text{xGD}) = \mathbf{0.903}$ ($R^2 = \mathbf{81.5\%}$, $p < 0.001$).
  - $r(\text{GF}, \text{xG\_for}) = \mathbf{0.957}$.
  - $r(\text{GD}, \text{xGD}) = \mathbf{0.947}$.
- **Figures to Reference**:
  - **`figures/fig3_points_vs_xgd.png`**: Scatter plot with regression line and highlighted outlier teams.

---

### Section 7: External Market Benchmark (Closing Odds)
- **Source**: `football-data.co.uk` (Division E0, 2017/18 season).
- **Implied Fair Probabilities & Points**:
  $$P_k = \frac{1/O_k}{\sum 1/O_j}, \qquad xPts = 3 P_{\text{win}} + 1 P_{\text{draw}}$$
- **Key Correlation**:
  $$r(\text{xGD}, \text{market\_xPts}) = \mathbf{0.944} \qquad (R^2 = 89.1\%)$$
- **Corroboration of H4 Outliers**:
  - **Burnley**: Market expected **38.9 pts** (15th place). Actual: **54 pts** (+15.1 market surplus). Perfectly confirms our xG finding: their 7th place was driven by defensive variance (+16.0 goals prevented by Pope).
  - **Southampton**: Market expected **51.6 pts** (8th place). Actual: **36 pts** (-15.6 market deficit). Confirms our xG finding: underlying performance was mid-table, but negative conversion led to near-relegation.
- **Figures to Reference**:
  - **`figures/fig4_xgd_vs_market_odds.png`**: Scatter plot showing strong alignment ($r = 0.944$) between the event xG model and betting market consensus.

---

### Section 8: Discussion, Limitations & Future Work
- **Actionable Managerial Insights**:
  - Do not sack coaches based purely on goal difference or short-term results; evaluate underlying xGD (e.g., Southampton's tactical process was sound; Burnley's success was mathematically unrepeatable).
  - Player recruitment: prioritize players who consistently generate high-xG chances over players on short-term finishing hot streaks.
- **Technical Limitations**:
  - **Lack of Defender Tracking / Freeze Frames**: Wyscout 2017/18 event data records only the ball-carrier; defender proximity, blocking bodies, and goalkeeper position are unobserved (under-estimating pressure in Burnley's low block).
  - **Post-Shot xG (PSxG)**: Current model evaluates chance quality at the moment of shot execution; adding shot trajectory, velocity, and goal-mouth placement would separate shooter quality from goalkeeper performance.

---

## 🖼️ Figures Index (Saved in `report/figures/`)

1. **`fig1_roc_comparison.png`** (300 DPI): ROC curves for Baseline (0.765), Full LogReg (0.784), and Random Forest (0.761).
2. **`fig2_calibration_curve.png`** (300 DPI): Reliability diagram across 10 probability deciles comparing Model 1 (Brier 0.086) and Model 2 (Brier 0.087).
3. **`fig3_points_vs_xgd.png`** (300 DPI): League points vs. xGD ($r = 0.903$, $R^2 = 81.5\%$) with labeled team bubbles and outlier highlights.
4. **`fig4_xgd_vs_market_odds.png`** (300 DPI): External market validation comparing xGD against bookmaker market expected points ($r = 0.944$, $R^2 = 89.1\%$).

---

## 📚 Academic References Ready to Cite

```bibtex
@article{pappalardo2019public,
  title={A public data set of spatio-temporal match events in soccer competitions},
  author={Pappalardo, Luca and Cintia, Paolo and Rossi, Alessio and Massucco, Emanuele and Ferragina, Paolo and Pedreschi, Dino and Giannotti, Fosca},
  journal={Scientific Data},
  volume={6},
  number={1},
  pages={236},
  year={2019},
  publisher={Nature Publishing Group}
}

@misc{buchdahl2018football,
  title={Football-Data.co.uk Historical Betting Data},
  author={Buchdahl, Joseph},
  year={2018},
  url={https://www.football-data.co.uk/}
}

@inproceedings{lucey2014quality,
  title={“Quality vs quantity”: Improved shot prediction in soccer using trackable data},
  author={Lucey, Patrick and Bialkowski, Alina and Monfort, Mathew and Carr, Peter and Matthews, Iain},
  booktitle={8th Annual MIT Sloan Sports Analytics Conference},
  year={2014}
}
```
