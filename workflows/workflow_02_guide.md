# Workflow 02: Geometric Feature Engineering and Temporal Partitioning

**Workflow Name**: `02_feature_engineering.knwf`  
**Purpose**: Convert raw normalized coordinates into physical pitch dimensions ($105 \times 68\text{ m}$), compute primary geometric features (Euclidean distance to goal center and visual angle subtended by the goal posts), construct chronological train/test split flags, and export `shots_features.csv`.

---

## 🔄 Pipeline Overview

```text
[CSV Reader: shots_clean.csv] ──> [Math Formula: x_m] ──> [Math Formula: y_m]
                                                                  │
                                                                  ▼
[CSV Writer: shots_features.csv] <── [Rule Engine: is_train] <── [Math Formula: shot_angle_deg] <── [Math Formula: dist_goal_m]
```

---

## 🧩 Node-by-Node Breakdown

### 1. `CSV Reader` (Cleaned Shot Data)
- **Role**: Reads `../data/processed/shots_clean.csv` created by Workflow 01.
- **Input**: Cleaned table of **8,881 shot attempts** with parsed Wyscout tags and `gameweek`.

### 2. `Math Formula` (Pitch Length: `x_m`)
- **Role**: Scales normalized $x$-coordinates ($[0, 100]\%$) to standard pitch length ($105\text{ m}$).
- **Formula**:
  ```text
  $x_start$ * 1.05
  ```
- **Output Column**: `x_m` ($[0.0, 105.0]$ meters; target goal line sits at $x = 105.0$).

### 3. `Math Formula` (Pitch Width: `y_m`)
- **Role**: Scales normalized $y$-coordinates ($[0, 100]\%$) to standard pitch width ($68\text{ m}$).
- **Formula**:
  ```text
  $y_start$ * 0.68
  ```
- **Output Column**: `y_m` ($[0.0, 68.0]$ meters; target goal center sits at $y = 34.0$).

### 4. `Math Formula` (Euclidean Distance: `dist_goal_m`)
- **Role**: Calculates direct straight-line distance from shot location to the goal center $(105.0, 34.0)$ via Pythagorean theorem.
- **Formula**:
  ```text
  sqrt( (105.0 - $x_m$) * (105.0 - $x_m$) + (34.0 - $y_m$) * (34.0 - $y_m$) )
  ```
- **Output Column**: `dist_goal_m` (in meters).
- **Validation**: Penalty spot shots average **$10.97\text{ m}$**, perfectly consistent with regulation $11\text{ m}$ penalty spots.

### 5. `Math Formula` (Visual Goal Angle: `shot_angle_deg`)
- **Role**: Computes the angle (in degrees) subtended by the goal posts ($w = 7.32\text{ m}$, posts at $y = 30.34$ and $y = 37.66$).
- **Formula**:
  ```text
  abs( atan((37.66 - $y_m$) / (105.001 - $x_m$)) - atan((30.34 - $y_m$) / (105.001 - $x_m$)) ) * 57.29578
  ```
- **Technical Note**:
  - `105.001 - $x_m$` acts as a numerical safeguard against division by zero for tap-in attempts exactly on the goal line ($x_m = 105$).
  - `57.29578` converts radians to degrees ($180 / \pi$).
- **Output Column**: `shot_angle_deg` (degrees). Larger angles indicate a wider goal opening; acute angles near zero reflect narrow, defiladed chances from tight angles.

### 6. `Rule Engine` (Chronological Split: `is_train`)
- **Role**: Partitions shots temporally by Gameweek to prevent look-ahead bias and data leakage:
  ```text
  $gameweek$ <= 25 => 1
  TRUE => 0
  ```
- **Output Column**: `is_train` ($1$ for Training set, $0$ for Test set).
- **Split Distribution**:
  - **Train (GW 1–25)**: **5,921 shots** (66.7%), 646 goals (**10.91%** conversion).
  - **Test (GW 26–38)**: **2,960 shots** (33.3%), 342 goals (**11.55%** conversion).

### 7. `CSV Writer` (Feature Dataset Output)
- **Role**: Exports the enriched dataset to `../data/processed/shots_features.csv`.
- **Result**: Feature-complete table containing spatial metrics, anatomical and set-piece indicators, and validation split flags ready for Machine Learning modeling.

---

## 📈 Summary Statistics for Academic Report

| Feature | Min | Mean | Median | Max | Notes |
|---|---|---|---|---|---|
| `dist_goal_m` | $1.25\text{ m}$ | $18.59\text{ m}$ | $17.33\text{ m}$ | $80.92\text{ m}$ | Penalties average $10.97\text{ m}$. |
| `shot_angle_deg` | $0.96^\circ$ | $24.00^\circ$ | $18.83^\circ$ | $179.95^\circ$ | Narrow angles on wings; maximum on goal line. |
| `is_train` (Split) | $0$ | $0.667$ | $1$ | $1$ | GW 1–25: 5,921 / GW 26–38: 2,960. |
