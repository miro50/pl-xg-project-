# Premier League 2017/18 — Expected Goals (xG) Model

Progetto di gruppo dedicato all'analisi dei dati evento della Premier League (stagione 2017/18) e allo sviluppo di un modello predittivo di **Expected Goals (xG)** tramite **KNIME Analytics Platform**.

---

## 📌 Panoramica del Progetto

L'**Expected Goal (xG)** è una metrica avanzata utilizzata nella football analytics per quantificare la probabilità che un determinato tiro si trasformi in un goal. Il valore, compreso tra `0` e `1`, viene assegnato in base a una serie di fattori contestuali osservati al momento della conclusione (posizione sul campo, angolo rispetto alla porta, parte del corpo utilizzata, tipologia di azione e dinamica di gioco).

L'obiettivo di questo progetto è costruire una pipeline analitica end-to-end che:
1. **Importa ed esplora** oltre 640.000 eventi relativi a tutte le 380 partite della Premier League 2017/18 (dataset Wyscout).
2. **Estrae e pulisce** tutti gli eventi di tiro (Open Play, punizioni, rigori, colpi di testa).
3. **Esegue il Feature Engineering** per calcolare variabili geometriche (distanza, angolo di tiro) e contestuali (contropiede, assist, tipo di tocco).
4. **Addestra e confronta modelli di Machine Learning** (es. Logistic Regression, Random Forest, Gradient Boosted Trees) per stimare la probabilità di goal.
5. **Valuta le performance e la calibrazione** dei modelli (ROC-AUC, Log Loss / Brier Score, calibration plot).
6. **Produce insight di performance** su squadre e marcatori (es. confronto tra goal effettivi ed Expected Goals).

---

## 🗂️ Struttura del Repository

Il repository è organizzato secondo la seguente struttura modulare:

```text
pl-xg-project/
├── README.md              ← Descrizione generale del progetto del gruppo
├── data/
│   ├── raw/               ← Materiale originale grezzo (events/, matches.csv, ecc.)
│   │   └── README_data.md ← Documentazione originale del dataset (Wyscout)
│   └── processed/         ← Output intermedi e finali delle pipeline (shots_clean, shots_features, ecc.)
├── workflows/             ← Workflow ed esportazioni (.knwf) di KNIME Analytics Platform
├── docs/                  ← Brief del progetto, piano di lavoro, data dictionary e log delle decisioni
├── report/                ← Bozza della relazione finale, report analitico e figure
└── .gitignore             ← Regole per l'esclusione di file temporanei e di sistema
```

### Dettaglio Cartelle

- **`data/raw/`**: contiene l'intero dataset originale della stagione 2017/18. Include i 380 file CSV per singolo match nella cartella `events/` e tutte le tabelle di lookup correlate (`matches.csv`, `teams.csv`, `players.csv`, `lineups.csv`, `substitutions.csv`, `event_types.csv`, `tags.csv`). Per tutti i dettagli su coordinate del campo e tag degli eventi, consultare [`data/raw/README_data.md`](data/raw/README_data.md).
- **`data/processed/`**: raccoglie i dataset trasformati e filtrati generati dai workflow KNIME (es. tabella unificata dei soli tiri, dataset arricchito con le feature geometriche, predizioni finali del modello).
- **`workflows/`**: ospita i file di progetto e i workflow KNIME esportati (`.knwf`), strutturati per step logici (Ingestion, Preprocessing, Modeling, Evaluation).
- **`docs/`**: contiene la documentazione di governance del progetto:
  - [`docs/brief.md`](docs/brief.md): requisiti e perimetro dell'incarico.
  - [`docs/piano_progetto.md`](docs/piano_progetto.md): roadmap, milestone e divisione dei task.
  - [`docs/data_dictionary.md`](docs/data_dictionary.md): dizionario delle feature create e delle variabili utilizzate nel modello.
  - [`docs/decision_log.md`](docs/decision_log.md): tracciamento delle decisioni metodologiche e analitiche.
- **`report/`**: bozze della relazione scritta finale, slide di presentazione e grafici/visualizzazioni esportate (`report/figures/`).

---

## ⚽ Dataset & Specifiche Tecniche

- **Fonte**: Wyscout (Premier League 2017/18).
- **Partite**: 380 match di campionato.
- **Squadre**: 20 team.
- **Eventi totali**: ~643.150 record.
- **Coordinate**: normalizzate in percentuale `[0, 100]` su lunghezza `x` e larghezza `y`, sempre orientate dal punto di vista della squadra che attacca (porta avversaria centrata a `x = 100, y = 50`).
- **Dimensione campo approssimata**: $105 \times 68\text{ metri}$ ($x_{\text{metri}} \approx x \times 1.05$, $y_{\text{metri}} \approx y \times 0.68$).

---

## 🛠️ Strumenti Utilizzati

- **KNIME Analytics Platform** (v5.x o v4.x): piattaforma principale per l'ingestione, manipolazione dati, visualizzazione e addestramento dei modelli di Machine Learning.
- **Git & GitHub**: controllo versione del codice, della documentazione e dei workflow.
- **Markdown & LaTeX**: redazione della documentazione e reportistica tecnica.

---

## 👥 Membri del Gruppo

| Nome e Cognome | Ruolo Principale | Contatto / GitHub |
|---|---|---|
| *Membro 1* | Data Preparation & Feature Engineering | [@github-user](https://github.com/) |
| *Membro 2* | Model Training & Evaluation | [@github-user](https://github.com/) |
| *Membro 3* | Team/Player Insights & Reporting | [@github-user](https://github.com/) |
| *Membro 4* | Project Management & Documentation | [@github-user](https://github.com/) |

---

## 🚀 Istruzioni per Iniziare

1. **Clonare il repository**:
   ```bash
   git clone https://github.com/miro50/pl-xg-project-.git
   cd pl-xg-project-
   ```
2. **Esplorare i dati**:
   - Consultare [`data/raw/README_data.md`](data/raw/README_data.md) per comprendere il formato dei dati Wyscout e la gestione dei tag.
   - Esaminare le definizioni delle feature in [`docs/data_dictionary.md`](docs/data_dictionary.md).
3. **Aprire i workflow in KNIME**:
   - Avviare KNIME Analytics Platform.
   - Importare i workflow contenuti nella cartella `workflows/` (`File -> Import KNIME Workflow...`).
   - Assicurarsi che i nodi di lettura file puntino alla cartella `data/raw/` o ai percorsi relativi del workspace.
