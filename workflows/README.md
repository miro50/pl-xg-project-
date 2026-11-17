# KNIME Workflows

Questa cartella contiene i workflow realizzati con **KNIME Analytics Platform** per il progetto.

## Convenzione di Naming dei Workflow

I file `.knwf` esportati o le directory di workflow dovrebbero seguire la sequenza logica del progetto:

1. `01_data_ingestion.knwf`: lettura dei 380 file da `data/raw/events/`, unione in un'unica tabella e merge con `matches.csv`.
2. `02_shot_extraction_and_cleaning.knwf`: filtraggio dei soli eventi di tiro, decodifica dei tag (Goal, piede, testa, contropiede) ed esclusione degli autogol.
3. `03_feature_engineering.knwf`: calcolo delle coordinate in metri, calcolo trigonometrico di distanza euclidea e ampiezza dell'angolo visivo verso la porta.
4. `04_xg_modeling.knwf`: partizionamento Train/Test, addestramento dei modelli (Logistic Regression, Random Forest, GBT), predizione delle probabilità.
5. `05_model_evaluation.knwf`: scoring probabilistico (Log Loss, Brier Score), ROC Curve, Calibration plot.
6. `06_team_and_player_analysis.knwf`: aggregazione degli xG per giocatore e per squadra per il confronto con i goal effettivi.

## Percorsi Relativi in KNIME

Per garantire la portabilità tra i membri del gruppo, configurare i nodi lettori (CSV Reader / File Reader) utilizzando percorsi relativi al workspace o al workflow, ad esempio:
`knime://knime.workflow/../data/raw/` oppure tramite configurazione di percorso relativo al progetto.
