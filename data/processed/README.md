# Processed Data Directory

In questa cartella vengono salvati i file generati dalle pipeline di preprocessing e feature engineering realizzate in KNIME o tramite script:

- `shots_clean.csv`: dataset contenente esclusivamente gli eventi di conclusione a rete (Open play, punizioni dirette, rigori), con i tag principali estratti e validati.
- `shots_features.csv`: dataset arricchito con le feature geometriche (distanza in metri, angolo visivo, scostamento laterale), le variabili relative al giocatore e al contesto.
- `xg_predictions.csv`: dataset finale contenente le probabilità stimate dai diversi modelli (Logistic Regression, Random Forest, GBT) a confronto con l'esito reale (`is_goal`).

> Nota: file temporanei o intermedi molto pesanti non dovrebbero essere committati se rigenerabili dai workflow in `workflows/`.
