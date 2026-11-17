# Decision Log — Methodological & Architectural Decisions

This document registers all formal design, data processing, and modeling decisions made by the project group throughout the CRISP-DM lifecycle.

| ID | Date | Subject | Decision Taken | Rationale & Implications |
|---|---|---|---|---|
| **DEC-001** | 2026-11-17 | Repository Architecture | Modular folder structure (`data/raw`, `data/processed`, `workflows/`, `docs/`, `report/`). | Guarantees clear reproducibility, separates immutable raw sources from generated artifacts, and standardizes team handoffs. |
| **DEC-002** | 2026-11-17 | Project Scope & Topic Selection | Selected Expected Goals (xG) over alternatives (Score: 29/30 vs. Pass Completion 24, Pressing 22). | Highest feasibility and clear probabilistic framework in KNIME; direct alignment with course requirements. |
| **DEC-003** | 2026-11-17 | Shot Extraction Definition | Filter `eventId == 10` (sub 100), AND `eventId == 3` with `subEventId in {33, 35}`. | Omitting direct free-kicks and penalties would miss over 70 goals and bias the shooting distribution. |
| **DEC-004** | 2026-11-17 | Target Variable & Goalkeeper Filter | Target `is_goal` extracted exclusively from shot events matching regex `(^|.* )101( .*|$)`. | Goalkeeper save attempt events also carry tag 101 (representing goals conceded). Restricting to shot events prevents double-counting. |
| **DEC-005** | 2026-11-17 | Own Goals Handling | Own goals (`tag 102`) excluded from offensive xG training. | Own goals are defensive anomalies, not intentional shot attempts. Kept separately for match reconciliation. |
| **DEC-006** | 2026-11-17 | Data Leakage Safeguards | Strict exclusion of post-shot descriptors: tags `1201–1223` (mouth landing) and tags `1801/1802` (on/off target). | Including post-shot tags would leak target state, artificially inflating accuracy and rendering the model useless for live pre-shot evaluation. |
| **DEC-007** | 2026-11-17 | Validation Split Protocol | Chronological split by Gameweek (GW 1–25 train, GW 26–38 test) instead of random row split. | Prevents temporal data leakage and mimics real-world sports forecasting where historical games predict upcoming matches. |
| **DEC-008** | 2026-11-17 | Primary Evaluation Metrics | Primary: Brier Score, Log Loss (Cross-Entropy), and Calibration Curves. Secondary: ROC-AUC. Accuracy discarded. | Goals represent ~10–11% of shots (severe class imbalance). A dummy model predicting "no goal" achieves ~90% accuracy but 0 utility. Probability calibration is the core benchmark. |
| **DEC-009** | 2026-11-17 | External Data Sources | Ingest 2017/18 final Premier League table for points correlation; ingest bookmaker closing odds from football-data.co.uk as market benchmark. | Fulfills assignment requirement for external sources; validates H3 (points vs. xG vs. goals) and market comparison. |
