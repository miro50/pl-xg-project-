# KNIME Workflows

This directory hosts the workflows built using **KNIME Analytics Platform** for this project.

## Workflow Naming Conventions

Exported `.knwf` files or workflow directories should follow the sequential progression of the project pipeline:

1. `01_data_ingestion_and_reconciliation.knwf`: Reads all 380 match files from `data/raw/events/`, combines them into a single table, extracts shot candidates, and reconciles goal counts against `matches.csv`.
2. `02_shot_cleaning_and_tagging.knwf`: Filters exact shot events, parses Wyscout tags (goal, foot, header, counter-attack), and excludes own goals and goalkeeper save attempts.
3. `03_feature_engineering.knwf`: Converts normalized coordinates to pitch meters ($105 \times 68\text{ m}$), calculates euclidean distance to target goal center, and computes the subtended angle between the goal posts ($7.32\text{ m}$).
4. `04_xg_modeling.knwf`: Implements temporal partitioning (Gameweeks 1–25 Train, 26–38 Test), fits candidate models (Location Baseline, Logistic Regression, Random Forest), and outputs class probabilities.
5. `05_model_evaluation_and_calibration.knwf`: Evaluates probability quality using Brier Score, Log Loss (Cross-Entropy), ROC-AUC, and generates Calibration Curves (Reliability Diagrams).
6. `06_team_aggregation_and_residuals.knwf`: Aggregates cumulative xG per team, joins external league standings, and analyzes goals-vs-xG residuals against league points.

## Portability & Relative Paths in KNIME

To ensure seamless collaboration across all 6 group members' computers:
- Never use hardcoded absolute local file paths (e.g., `C:\Users\...`).
- Use relative workflow paths inside reader nodes (`CSV Reader`), such as:
  `knime://knime.workflow/../data/raw/` or `knime://knime.workflow/../data/processed/`.
- Always **Reset Workflow** (nodes should be yellow, not green) before saving and committing to Git to prevent bloated cached data files from polluting the repository.
