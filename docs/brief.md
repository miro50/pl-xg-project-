# Project Brief — Premier League Expected Goals (xG) Model

## 1. Obiettivo Generale
Costruire un modello predittivo per stimare gli **Expected Goals (xG)** a partire dagli eventi di gioco della Premier League 2017/18, utilizzando come piattaforma analitica primaria **KNIME Analytics Platform**.

## 2. Background e Contesto
Gli Expected Goals quantificano la qualità delle occasioni da goal generate o concesse da una squadra. A differenza della semplice conta dei tiri totali o nello specchio della porta, l'xG assegna a ciascuna conclusione una probabilità oggettiva basata su dati storici:
- Un tiro dal dischetto del rigore ha storicamente un xG di circa `0.76` - `0.79`.
- Un tiro scagliato da 30 metri da posizione defilata ha un xG vicino a `0.01` - `0.03`.
- Un tiro da centro area ravvicinato senza difensori può superare `0.50`.

Attraverso questo modello è possibile analizzare la qualità realizzativa e difensiva di squadre e giocatori al di là del risultato numerico finale.

## 3. Requisiti di Progetto
- **Data Pipeline**:
  - Unione dei file evento delle 380 partite della stagione (`data/raw/events/`).
  - Filtraggio accurato di tutti i tiri (`eventId == 10` e sub-eventi rilevanti, rigori e punizioni dirette).
  - Gestione corretta dei tag (es. Tag 101 Goal, 401/402/403 piede sx/dx o testa, 1901 contropiede).
- **Feature Engineering**:
  - Calcolo della distanza in metri dalla linea di porta (centro porta a $x = 105\text{ m}, y = 34\text{ m}$).
  - Calcolo dell'angolo visivo verso i due pali della porta.
  - Informazioni situazionali: tipo di tiro (azione manovrata, calcio di punizione, contropiede, colpo di testa).
  - Informazioni temporali e contestuali (minuto, punteggio corrente se calcolabile).
- **Modellazione**:
  - Benchmark con modello baseline (es. Regressione Logistica semplice basata solo su distanza e angolo).
  - Modelli avanzati (es. Gradient Boosted Trees, Random Forest).
  - Strategia di validazione (Cross-Validation o Train/Test split stratificato o temporale).
- **Valutazione e Diagnostica**:
  - Metriche probabilistiche: Brier Score, Log Loss (Cross-Entropy).
  - Metriche di discriminazione: ROC-AUC, Precision-Recall AUC.
  - Calibration Curve (Reliability Diagram) per verificare che la probabilità predetta rifletta la frequenza reale di goal.
- **Deliverable**:
  - Repository GitHub organizzato e pulito.
  - Dataset puliti e feature set in `data/processed/`.
  - Workflow KNIME documentati ed eseguibili in `workflows/`.
  - Documentazione in `docs/` e report finale con figure in `report/`.
