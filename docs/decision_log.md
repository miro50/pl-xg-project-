# Decision Log — Architectural & Methodological Decisions

Questo registro tiene traccia delle scelte metodologiche, dei vincoli tecnici e delle convenzioni adottate dal gruppo durante l'evoluzione del progetto.

| ID | Data | Argomento | Decisione Adottata | Motivazione / Note |
|---|---|---|---|---|
| **DEC-001** | 2026-11-17 | Struttura Repository | Adozione dello standard modulare (`data/raw`, `data/processed`, `workflows/`, `docs/`, `report/`). | Garantisce riproducibilità, separazione netta tra dati grezzi e trasformati, e facilità di collaborazione tra membri. |
| **DEC-002** | 2026-11-17 | Gestione Coordinate Campo | Trasformazione in metri assumendo pitch $105 \times 68\text{ m}$. Porta avversaria posizionata a $(105, 34)$. | Le percentuali Wyscout rendono le distanze euclidee non conformi alla fisica reale (un delta su Y pesa diversamente da un delta su X). |
| **DEC-003** | 2026-11-17 | Parsing dei Tag Wyscout | Uso di regex con boundary o spazi (`(.* )?101( .*)?`) invece di match per sottostringa semplice. | Evita falsi positivi: il tag `101` (Goal) è contenuto in `1101`. |
| **DEC-004** | 2026-11-17 | Gestione Autogol (Own Goals) | Esclusione dei tiri marcati come autogol (`tag 102`) dal training set dell'xG dei tiri. | Gli autogol non rappresentano una conclusione intenzionale verso la porta avversaria e falserebbero la stima dell'xG offensivo. |
| **DEC-005** | 2026-11-17 | Trattamento Calci di Rigore | Modellazione separata o feature dummy `is_penalty`. | I calci di rigore hanno una dinamica statica a distanza fissa (11 metri) con probabilità di trasformazione nota (~76-79%). Devono essere isolati per non distorcere le relazioni continue di distanza/angolo. |
| **DEC-006** | 2026-11-17 | Metriche di Valutazione Primarie | Scelta di **Log Loss (Cross-Entropy)** e **Brier Score** affiancate a **ROC-AUC**. | Poiché l'xG deve essere una stima di probabilità ben calibrata, le metriche probabilistiche (Brier Score/Log Loss) e i Calibration Plots sono più indicativi dell'accuratezza o del solo AUC. |
