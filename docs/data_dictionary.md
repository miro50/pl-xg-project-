# Data Dictionary — Premier League 2017/18 xG Project

Questo documento descrive sia i dati grezzi originali (Wyscout) che le variabili derivate/calcolate introdotte durante la fase di Feature Engineering.

---

## 1. Dati Grezzi (Raw Data)

### Eventi (`data/raw/events/match_<matchId>.csv`)
Ogni riga rappresenta un evento verificatosi durante una partita:

| Variabile | Tipo | Descrizione |
|---|---|---|
| `id` | Integer | Identificativo univoco dell'evento |
| `matchId` | Integer | ID partita (chiave per `matches.csv`) |
| `teamId` | Integer | ID squadra che compie l'azione (chiave per `teams.csv`) |
| `playerId` | Integer | ID calciatore (chiave per `players.csv`). `0` se non associato |
| `matchPeriod` | String | Periodo di gioco: `1H` (primo tempo) o `2H` (secondo tempo) |
| `eventSec` | Float | Secondi trascorsi dall'inizio del tempo |
| `eventId` | Integer | Categoria macro dell'evento (`10` = Shot, `8` = Pass, `3` = Free Kick, ecc.) |
| `eventName` | String | Nome descrittivo della macro-categoria |
| `subEventId` | Integer | Sotto-categoria dell'evento (es. `100` Shot, `35` Penalty, `80` Cross) |
| `subEventName` | String | Nome descrittivo della sotto-categoria |
| `x_start` | Float | Coordinata X iniziale in percentuale `[0, 100]` (0 = porta propria, 100 = porta avversaria) |
| `y_start` | Float | Coordinata Y iniziale in percentuale `[0, 100]` (0 = linea laterale sinistra, 100 = destra) |
| `x_end` | Float | Coordinata X finale in percentuale |
| `y_end` | Float | Coordinata Y finale in percentuale |
| `tags` | String | Elenco di tag separati da spazio che descrivono esito e modalità (es. `101 1801 401`) |

### Lookup Principali
- **`matches.csv`**: data, giornata (`gameweek`), team casa e trasferta, risultato finale e primo tempo.
- **`players.csv`**: anagrafica giocatori (nome, ruolo, piede preferito, altezza, peso, nazionalità).
- **`teams.csv`**: anagrafica squadre (nome, città, sigla).
- **`tags.csv`**: mappatura dei codici tag (es. `101`: Goal, `1801`: Accurate, `401`: Piede sinistro, `402`: Piede destro, `403`: Testa/corpo, `1901`: Contropiede).

---

## 2. Dataset Filtrato Tiri (`shots_clean.csv`)

Eventi selezionati con `eventId == 10` (Shot) o `subEventId == 35` (Penalty) o tiri diretti su punizione.

| Variabile | Tipo | Descrizione |
|---|---|---|
| `is_goal` | Binary (0/1) | Target del modello. `1` se il tag `101` è presente ed è un tiro effettivo, altrimenti `0` |
| `is_penalty` | Binary (0/1) | `1` se tiro da calcio di rigore |
| `is_header` | Binary (0/1) | `1` se colpo di testa (tag `403`), altrimenti `0` |
| `is_counter` | Binary (0/1) | `1` se azione da contropiede (tag `1901`) |
| `body_part` | Categorical | `left_foot`, `right_foot`, `head/other` ricavato dai tag `401`, `402`, `403` |

---

## 3. Variabili Derivate & Feature Engineering (`shots_features.csv`)

### Conversioni Geometriche
Assumendo dimensioni standard del campo da gioco di $105 \times 68\text{ metri}$:
- $x_{\text{m}} = x_{\text{start}} \times 1.05$
- $y_{\text{m}} = y_{\text{start}} \times 0.68$
- Centro della porta avversaria: $(x_{\text{goal}}, y_{\text{goal}}) = (105.0, 34.0)$
- Pali della porta (larghezza porta regolamentare $7.32\text{ metri}$):
  - Palo sinistro ($P_1$): $(105.0, 34.0 - 3.66) = (105.0, 30.34)$
  - Palo destro ($P_2$): $(105.0, 34.0 + 3.66) = (105.0, 37.66)$

| Feature | Unità | Formula / Definizione |
|---|---|---|
| `shot_dist_m` | Metri | Distanza euclidea dal centro della porta: $\sqrt{(105 - x_{\text{m}})^2 + (34 - y_{\text{m}})^2}$ |
| `shot_angle_rad` / `shot_angle_deg` | Gradi/Radianti | Angolo sotteso dai due pali rispetto al punto di tiro: $\theta = \arccos\left(\frac{d_1^2 + d_2^2 - w^2}{2 \cdot d_1 \cdot d_2}\right)$ dove $w = 7.32\text{ m}$ |
| `dist_center_y` | Metri | Distanza laterale dall'asse centrale del campo: $|y_{\text{m}} - 34.0|$ |
| `minute` | Integer | Minuto effettivo di gioco (calcolato da `matchPeriod` ed `eventSec`) |
| `is_strong_foot` | Binary (0/1) | Incrocio tra piede preferito del giocatore (`players.csv`) e piede usato per il tiro |
