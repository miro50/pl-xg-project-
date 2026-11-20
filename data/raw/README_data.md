# Premier League 2017/18 event data (Wyscout)

One complete season of English Premier League event data: 380 matches, 20 teams and 643,150 on-ball
events (passes, shots, duels, free kicks and more). Each event has a time, a player, a team, a pitch
location and outcome tags. All files are CSV (comma-separated, UTF-8, with a header row).

## Files

| File | One row is | Contents |
|---|---|---|
| `events/match_<matchId>.csv` | one event | every event of one match, in the order they happened (380 files) |
| `matches.csv` | one match | date, gameweek, venue, home and away team, full-time and half-time score |
| `lineups.csv` | one player in one match | starting line-up and bench, with goals and cards in that match |
| `substitutions.csv` | one substitution | match, team, minute, player in, player out |
| `teams.csv` | one team | team id, name, city |
| `players.csv` | one player | name, role, foot, height, weight, birth date, nationality |
| `event_types.csv` | one event type | event and sub-event ids with their names |
| `tags.csv` | one tag | tag ids with their names, such as 101 Goal or 1801 Accurate |
| `premier_league_table_2017_18.csv` | one team (external) | official final standings: Pos, W, D, L, GF, GA, GD, Pts |
| `football_data_odds_2017_18.csv` | one match (external) | pre-match closing odds and implied probabilities from football-data.co.uk |

## Event columns

Every event file has the same 15 columns:

| Column | Meaning |
|---|---|
| `id` | event id |
| `matchId`, `teamId`, `playerId` | join to `matches.csv`, `teams.csv` and `players.csv`; `playerId` 0 means no player was recorded |
| `matchPeriod` | `1H` or `2H` |
| `eventSec` | seconds since the start of that half |
| `eventId`, `eventName` | the action, for example 8 Pass or 10 Shot |
| `subEventId`, `subEventName` | its sub-type, for example 80 Cross or 35 Penalty |
| `x_start`, `y_start` | where the action started |
| `x_end`, `y_end` | where it ended (empty for a few fouls) |
| `tags` | outcome and manner as space-separated tag ids, for example `101 1801` |

### Combining the match files

All 380 event files have the same columns, so they can be stacked into one table of 643,150 rows. In
KNIME, point the CSV Reader at the `events` folder (reading the files in a folder) to read and
concatenate them in one step. Every row keeps its `matchId`, so nothing is lost by stacking.

### Tags

`tags.csv` lists all 59 tag ids. The most useful ones:

| Tag | Meaning | Tag | Meaning |
|---|---|---|---|
| 101 | Goal | 1801 | Accurate |
| 102 | Own goal | 1802 | Not accurate |
| 301 | Assist | 401 / 402 | Left foot / right foot |
| 302 | Key pass | 403 | Head or body |
| 1901 | Counter attack | 1201–1223 | where a shot reached the goal mouth |
| 701 / 702 / 703 | Duel lost / neutral / won | 1601 | Sliding tackle |
| 1401 | Interception | 2001 | Dangerous ball lost |

There is no separate tackle event: tackles are duels (for example *Duel / Ground defending duel*) with
tags for the outcome (701–703) and for a sliding tackle (1601). An interception (1401) is tagged on the
intercepting player's own action, such as a touch, pass or clearance. Clearances are the sub-event *Others on the
ball / Clearance*; their tag 1501 is never used.

To turn a tag into a yes/no column, match the **whole id**, not a piece of text: `101` is also contained
in `1101`. In a KNIME Rule Engine, for example:

```
$tags$ MATCHES "(.* )?101( .*)?" => 1
TRUE => 0
```

## Pitch coordinates

Coordinates are percentages of the pitch length (`x`) and width (`y`), from 0 to 100, **always seen from
the team performing the action**:

- `x = 0` is that team's own goal line and `x = 100` the opponent's goal line, in both halves. Every
  team attacks from left to right in its own events, so shots and passes can be compared directly.
- `y = 0` is the left touchline of that team as it attacks, `y = 100` the right touchline.
- The centre of the opponent's goal is at `(100, 50)`.

Two consequences:

- Events of the two teams in one match are in mirrored frames. Only if you want to show both teams on
  one pitch, mirror one team: `x' = 100 − x`, `y' = 100 − y`.
- A chart with `y` pointing up shows the pitch upside down (left side at the bottom). For a natural
  picture, plot `100 − y` or reverse the chart's y axis.

Coordinates are not metres. Pitch sizes differ between stadiums; a common approximation is
105 × 68 m, so `x` metres ≈ `x × 1.05` and `y` metres ≈ `y × 0.68`.

## Known quirks

- Some positions are placeholders at exactly `(0, 0)` or `(100, 100)`: the end position of every shot,
  the start of goal kicks and of goalkeeper events, and the end of about 1% of passes (mostly
  unsuccessful crosses).
- Tag 101 Goal also appears on goalkeeper *Save attempt* events, where it marks a goal conceded.
- `currentTeamId` in `players.csv` is the player's club when the data was published, not necessarily his
  club in 2017/18. Use the `teamId` of his events or line-ups for the season's team.
- Four players in `lineups.csv` have no row in `players.csv`; the source has no details for them.
- The data is not perfect: compare your counts with the scores in `matches.csv`.

## Source and licence

1. **Wyscout Spatio-Temporal Match Event Dataset**:
   Pappalardo, L., Cintia, P., Rossi, A., Massucco, E., Ferragina, P., Pedreschi, D. and Giannotti, F.
   (2019). A public data set of spatio-temporal match events in soccer competitions. *Scientific Data* 6,
   236. <https://doi.org/10.1038/s41597-019-0247-7>. Data from <https://figshare.com/collections/Soccer_match_event_dataset/4415000>,
   licensed CC BY 4.0. The published JSON files were converted to CSV: every event value is unchanged,
   and the team and player files were reduced to the Premier League and their main fields. Cite the paper in your report.

2. **External League Standings**:
   Premier League Official 2017/18 Final Table. Sourced from official league records (`data/raw/premier_league_table_2017_18.csv`).

3. **External Market Benchmark (Bookmaker Odds)**:
   Football-Data.co.uk (Joseph Buchdahl). Historical betting odds data for the English Premier League 2017/18 season (`data/raw/football_data_odds_2017_18.csv`). Sourced from <https://www.football-data.co.uk/englandm.php> (Division E0). Contains pre-match closing odds used to derive market implied probabilities and benchmark team performance.
