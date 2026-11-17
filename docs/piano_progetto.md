# Piano di Progetto (Project Plan & Roadmap)

## Milestone e Fasi Operative

| Fase | Attività Principali | Output / Deliverable | Stato |
|---|---|---|---|
| **Fase 1: Setup & Ingestione** | Strutturazione repository, ispezione file grezzi, stacking dei 380 match in KNIME | `data/raw/`, `docs/`, `workflows/01_data_ingestion.knwf` | ✅ Completata |
| **Fase 2: Preprocessing & Selezione Tiri** | Filtro degli eventi tiro, unione con metadati (matches, players, teams), estrazione tag | `data/processed/shots_clean.csv`, `workflows/02_shot_extraction.knwf` | ⏳ Pianificata |
| **Fase 3: Feature Engineering** | Conversione coordinate in metri, calcolo distanza euclidea e angolo visivo, codifica dummy tag | `data/processed/shots_features.csv`, `workflows/03_feature_engineering.knwf` | ⏳ Pianificata |
| **Fase 4: Modeling & Validazione** | Addestramento modelli (Logistic Regression, GBT), Cross-Validation, iperparametri | Modelli addestrati, metriche di validazione | ⏳ Pianificata |
| **Fase 5: Valutazione & Calibrazione** | Calcolo Brier Score, Log Loss, ROC-AUC, curve di calibrazione | Figure calibrazione e ROC in `report/figures/` | ⏳ Pianificata |
| **Fase 6: Analisi Statistica & xG per Team/Player** | Aggregazione xG per squadra/giocatore, confronto con reti reali, mappa tiri | Tabelle e grafici per il report | ⏳ Pianificata |
| **Fase 7: Finalizzazione Report & Presentazione** | Stesura del report finale, revisione codice e documentazione | `report/final_report.pdf`, slide | ⏳ Pianificata |

---

## Assegnazione Ruoli & Responsabilità

- **Data Ingestion & Cleaning**: verifica integrità match, concatenazione tabelle eventi, gestione valori mancanti e tag Wyscout.
- **Feature Engineering & Geometria**: formule trigonometriche in KNIME (Math Formula node o Python node), mapping coordinate reali $105 \times 68\text{ m}$.
- **Machine Learning & Tuning**: configurazione nodi KNIME (Partitioning, Logistic Regression Learner, Tree Ensemble Learner, GBT Learner), ottimizzazione soglie e calibrazione probabilità.
- **Business Intelligence & Reporting**: grafici e visualizzazioni (shot map, xG over/under performance per attaccante), stesura del documento finale.
