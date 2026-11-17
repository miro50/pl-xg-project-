# Data Dictionary — Premier League 2017/18 xG Project

**Dataset Source**: Wyscout, published in Pappalardo et al. (2019), *Scientific Data*, CC BY 4.0.  
**Pitch Conventions**: Standard normalized dimensions $x, y \in [0, 100]$. In physical meters: length = $105\text{ m}$ ($x \times 1.05$), width = $68\text{ m}$ ($y \times 0.68$). Attacking direction is always left-to-right (goal center at $x = 105.0\text{ m}, y = 34.0\text{ m}$).

---

## 1. Raw Event Table (`events/match_<id>.csv`)

All 380 match files share identical 15 columns:

| Column | Type | Description |
|---|---|---|
| `id` | Integer | Unique identifier of the event. |
| `matchId` | Integer | Unique identifier of the match (foreign key to `matches.csv`). |
| `teamId` | Integer | Team performing the action (foreign key to `teams.csv`). |
| `playerId` | Integer | Player performing the action (`0` if unassigned; foreign key to `players.csv`). |
| `matchPeriod` | String | `1H` (first half) or `2H` (second half). |
| `eventSec` | Float | Timestamp in seconds elapsed since half kickoff. |
| `eventId` | Integer | High-level event category (`10` = Shot, `3` = Free Kick, `8` = Pass, etc.). |
| `eventName` | String | Description of the macro event. |
| `subEventId` | Integer | Specific sub-event code (`100` = Shot, `35` = Penalty, `33` = Free-kick shot). |
| `subEventName` | String | Description of the sub-event. |
| `x_start` | Float | Percentage coordinate along pitch length $[0, 100]$. |
| `y_start` | Float | Percentage coordinate along pitch width $[0, 100]$. |
| `x_end` | Float | End coordinate $x$ (Note: placeholders `0` or `100` for shots; unusable). |
| `y_end` | Float | End coordinate $y$ (Note: placeholders `0` or `100` for shots; unusable). |
| `tags` | String | Space-delimited string of integer tags describing outcomes and descriptors. |

---

## 2. Shot Extraction & Filtering Rules

A shot candidate is identified by meeting any of these criteria:
- `eventId == 10` (`subEventId == 100`)
- `eventId == 3` AND `subEventId == 35` (Penalty)
- `eventId == 3` AND `subEventId == 33` (Direct Free Kick shot)

### Target Variable
- `is_goal`: Binary ($1$ if tag `101` is present in `tags`, $0$ otherwise).  
  *Extraction Rule*: Match `tags` with regular expression `(^|.* )101( .*|$)`.  
  *Exclusion*: Exclude own goals (`tag 102`) and goalkeeper save attempt events.

---

## 3. Engineered Features (`shots_features.csv`)

### Geometric Variables (Hypothesis H1)
Target goal line is located at $x = 105\text{ m}$. The goal line center is at $y = 34.0\text{ m}$.  
Goal width $w = 7.32\text{ m}$. Goal posts are at $P_1 = (105.0, 30.34)$ and $P_2 = (105.0, 37.66)$.

Let $(x_m, y_m) = (x_{\text{start}} \times 1.05, y_{\text{start}} \times 0.68)$.

| Feature Name | Type | Formula / Definition | Unit |
|---|---|---|---|
| `x_m` | Numeric | $x_{\text{start}} \times 1.05$ | Meters |
| `y_m` | Numeric | $y_{\text{start}} \times 0.68$ | Meters |
| `dist_goal_m` | Numeric | $\sqrt{(105.0 - x_m)^2 + (34.0 - y_m)^2}$ | Meters |
| `dist_center_y_m` | Numeric | $|y_m - 34.0|$ | Meters |
| `shot_angle_rad` | Numeric | Subtended angle: $\arccos\left(\frac{d_1^2 + d_2^2 - w^2}{2 d_1 d_2}\right)$ where $d_1 = \text{dist}((x_m,y_m), P_1)$ and $d_2 = \text{dist}((x_m,y_m), P_2)$ | Radians |
| `shot_angle_deg` | Numeric | $\text{shot\_angle\_rad} \times \frac{180}{\pi}$ | Degrees |

### Contextual & Categorical Variables
Extracted using regex boundary matching on the `tags` column:

| Feature Name | Tag ID | Condition / Definition |
|---|---|---|
| `is_left_foot` | `401` | `1` if tag `401` is present, else `0` |
| `is_right_foot` | `402` | `1` if tag `402` is present, else `0` |
| `is_header_body` | `403` | `1` if tag `403` is present, else `0` |
| `is_counter_attack` | `1901` | `1` if tag `1901` is present, else `0` |
| `is_penalty` | N/A | `1` if `subEventId == 35`, else `0` |
| `is_free_kick` | N/A | `1` if `subEventId == 33`, else `0` |
| `gameweek` | N/A | Match gameweek joined from `matches.csv` ($1 \dots 38$) |
| `is_train` | Binary | `1` if $\text{gameweek} \le 25$, `0` if $\text{gameweek} \ge 26$ |

---

## 4. Leakage Traps (Strictly Forbidden as Features)

The following attributes occur **after** or **during** the shot outcome and must **never** enter the feature vector:
- `tags 1201–1223`: Goal mouth coordinates (where the ball landed or was intercepted).
- `tag 1801` (Accurate / On target) and `tag 1802` (Not accurate / Off target).
- `x_end`, `y_end`: Placeholder coordinates.
