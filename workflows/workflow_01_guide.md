# Workflow 01: Shot Extraction and Data Reconciliation

**Workflow Name**: `01_shot_extraction_and_reconciliation.knwf`  
**Purpose**: Ingest raw event data across all 380 matches, filter shot events, parse tactical and anatomical tags, append match metadata (`gameweek`), perform quality control reconciliation, and export the standardized shot dataset.

---

## 🔄 Pipeline Overview

```text
[CSV Reader: events/] ──> [Rule-based Row Filter] ──> [Rule Engine: is_goal]
                                                               │
                                                               ▼
[CSV Reader: matches.csv] ──> [Joiner (on matchId)] <── [Rule Engine: attributes]
                                      │
                                      ▼
                             [CSV Writer: shots_clean.csv]
```

---

## 🧩 Node-by-Node Breakdown

### 1. `CSV Reader` (Raw Events)
- **Role**: Ingests all 380 match CSV files located in `../data/raw/events/` by reading "Files in folder".
- **Input**: 380 CSV files.
- **Output**: Unified table of **643,150 rows** and 15 columns representing all on-ball events of the 2017/18 season.

### 2. `Rule-based Row Filter` (Shot Event Isolation)
- **Role**: Filters out non-shooting events (passes, tackles, fouls) while avoiding the common domain trap of selecting only `eventId == 10`.
- **Logic**:
  ```text
  $eventId$ = 10 => TRUE
  $eventId$ = 3 AND ($subEventId$ = 35 OR $subEventId$ = 33) => TRUE
  TRUE => FALSE
  ```
  *(Include TRUE matches)*.
- **Output**: Exactly **8,881 shot attempts** (8,451 open-play shots, 80 penalties, 350 direct free-kick shots).

### 3. `Rule Engine` (Target Variable: `is_goal`)
- **Role**: Constructs the binary target column `is_goal` indicating whether a shot resulted in a goal.
- **Logic**:
  ```text
  $tags$ MATCHES "(.* )?101( .*)?" => 1
  TRUE => 0
  ```
  *(Uses boundary matching to avoid false positives with tag `1101`)*.
- **Output**: **988 goals** ($1$) and **7,893 non-goals** ($0$), representing an overall conversion baseline of **11.12%**.

### 4. `Rule Engine` Chained Nodes (Shot Attributes)
- **Role**: Creates binary descriptor flags providing anatomical and set-piece context:
  - `is_header`: `$tags$ MATCHES "(.* )?403( .*)?" => 1, TRUE => 0`
  - `is_left_foot`: `$tags$ MATCHES "(.* )?401( .*)?" => 1, TRUE => 0`
  - `is_right_foot`: `$tags$ MATCHES "(.* )?402( .*)?" => 1, TRUE => 0`
  - `is_penalty`: `$subEventId$ = 35 => 1, TRUE => 0`
  - `is_free_kick`: `$subEventId$ = 33 => 1, TRUE => 0`

### 5. `CSV Reader` (Matches Metadata)
- **Role**: Reads `../data/raw/matches.csv` (380 rows) containing official dates, venues, full-time scores, and gameweeks.

### 6. `Joiner` (Gameweek Integration)
- **Role**: Joins shot records with match metadata using `matchId` as the primary key.
- **Configuration**: Inner Join matching on `matchId`; selects `gameweek` from the right table.
- **Purpose**: Appends `gameweek` ($1 \dots 38$) to every shot record, which is required for the temporal train/test split (Gameweeks 1–25 Train vs. 26–38 Test).

### 7. `CSV Writer` (Output Dataset)
- **Role**: Exports the cleaned, self-contained dataset to `../data/processed/shots_clean.csv`.
- **Result**: Compact, structured table of 8,881 shot rows ready for trigonometric feature engineering.

---

## 📊 Data Quality & Reconciliation Note (For Final Report)

A core CRISP-DM Data Understanding milestone is reconciling event counts against official records:
- **Total goals in `matches.csv`**: **1,018**
- **Goals from shot events**: **988**
- **Own goals (`tag 102`)**: **29** (occur on defensive touches/clearances, excluded from shooting xG)
- **Sum**: $988 + 29 = 1,017$
- **Documented Anomaly**: Exactly 1 goal in the entire season is missing from the shot event stream: in Match ID `2499781` (Chelsea 0–1 Manchester City), Kevin De Bruyne's 67th-minute winner was omitted as a shot event by Wyscout, but recorded on the goalkeeper's `Save attempt` with tag 101.
