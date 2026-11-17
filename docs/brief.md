# Project Brief — Beyond the Scoreline: An Expected Goals Model for the 2017/18 Premier League

**Course**: Project 3, Football Analytics (Data Science Course, Jönköping University)  
**Methodology**: CRISP-DM | **Platform**: KNIME Analytics Platform  
**Team**: Group of 6  
**Key Deadlines**:
- Weekly Mandatory Online Meetings: Commencing 23 November 2026
- Final Project Submission: 14 December 2026, 23:59 CET
- Final Presentations: 17–18 December 2026 (Mandatory)

---

## 1. Project Background & Rationale
Soccer matches are notoriously low-scoring contests (~2.7 goals per game on average), making raw goal counts susceptible to extreme randomness and short-term variance. Traditional match statistics (total shots, shots on target) treat all attempts identically regardless of danger. 

**Expected Goals (xG)** remedies this limitation by assigning each attempt a probabilistic value $[0, 1]$ representing the historical conversion probability of a shot taken under similar conditions. 

By modeling shot quality across all 380 games of the 2017/18 Premier League, this study evaluates whether chance quality provides a truer reflection of team capability and league standing than raw goal totals, and quantifies team-level over- and under-performance.

---

## 2. Alternatives Considered & Selection Matrix
During project ideation, the group evaluated six potential analytical directions scored out of 30 points across data feasibility, relevance, and analytical depth:

| Direction | Score (/30) | Status | Notes |
|---|---|---|---|
| **Expected Goals (xG) Model** | **29/30** | **Selected** | Direct shot-level granularity; clear probabilistic evaluation; actionable insights. |
| Pass Completion Modeling | 24/30 | Deprioritized | High data volume, complex sequence modeling; secondary value. |
| Pressing / PPDA Analysis | 22/30 | Optional Scope | May be included as a brief extension if ahead of schedule. |
| Playing Styles / Tactical Clustering | 21/30 | Deprioritized | Difficult to ground in hard predictive metrics. |
| Player Similarity Profiling | 19/30 | Deprioritized | High dimensional dimensionality reduction; less cohesive with team outcomes. |
| Game-State Effects Analysis | 19/30 | Deprioritized | Complex sequence reconstruction needed. |

---

## 3. Research Questions & Hypotheses

### Research Questions
- **RQ1**: How does scoring probability depend on shot location and type (distance, visual angle, body part, shot type)?
- **RQ2**: Which model (logistic regression vs. random forest) delivers better-calibrated probabilities on unseen data?
- **RQ3**: Does aggregated team xG explain final league points better than actual goals scored?
- **RQ4**: Which teams scored significantly more or fewer goals than their chance quality suggested, and is this divergence consistent?

### Hypotheses
- **H1**: Distance and visual angle are the single strongest predictors of goal probability; additional variables provide marginal refinements.
- **H2**: Non-linear models (Random Forest) provide only minor gains in discrimination (AUC) over Logistic Regression, while probability calibration is the critical performance benchmark.
- **H3**: Cumulative team xG correlates more strongly with final league points ($R^2$, Pearson $r$) than raw goals scored.
- **H4**: Season-long goals-vs-xG gaps are largely attributable to finishing and goalkeeping variance rather than systemic team superiority.

---

## 4. Dataset & Traps to Handle

- **Source**: Wyscout 2017/18 Premier League, published in Pappalardo et al. (2019), *Scientific Data*, CC BY 4.0.
- **Scale**: 380 matches, 643,150 on-ball events in `data/raw/events/`.

### Critical Technical Traps
1. **Shot Event Extraction**:
   - `eventId == 10` (`subEventId == 100` Shot).
   - `eventId == 3` with `subEventId == 35` (Penalty).
   - `eventId == 3` with `subEventId == 33` (Free kick shot).
2. **Goal Tag Extraction**:
   - Match tag `101` (Goal) using exact regular expression `(.* )?101( .*)?` to prevent false positive matches with composite IDs such as `1101`.
   - Never extract tag `101` from `Save attempt` goalkeeper events.
3. **Own Goals**:
   - Tag `102` denotes an own goal and occurs on non-shot actions. Excluded from offensive xG model.
4. **Data Leakage Prohibition**:
   - Exclude post-shot information: tags `1201–1223` (goal mouth coordinates) and tags `1801/1802` (accuracy).
5. **Pitch Coordinates**:
   - $x, y \in [0, 100]$. In meters: $x_{\text{m}} = x \times 1.05$, $y_{\text{m}} = y \times 0.68$. Center of target goal is $(105, 34)$.

---

## 5. External Data Integration
- **Mandatory External Source**: 2017/18 Premier League final standings table (points, goal difference, ranking).
- **Secondary External Benchmark (Market Wisdom)**: Closing bookmaker betting odds from [football-data.co.uk](https://www.football-data.co.uk) to benchmark model expectations against market implied probabilities.
