# Project Plan: Weekly Plan for the Team

Project 3, Football Analytics | Data Science (TDSR22) 

This plan lists what the team does each week until the presentations. The whole team is responsible for the whole project (see section 2).

## 1. Timeline

| Week | Dates | Focus |
|---|---|---|
| 1 | 16-22 Nov | Kick-off: group set-up, data understanding |
| 2 | 23-29 Nov | First build: data preparation, first models, report draft (meeting 1) |
| 3 | 30 Nov-6 Dec | Build: finish the workflow parts, one first dashboard page per person (meeting 2) |
| 4 | 7-13 Dec | Integrate and finish: final dashboard, report edit, clean-run test, slides (meeting 3) |
| Submission | Mon 14 Dec, 23:59 | Report and KNIME workflow with dashboards on Canvas. Confirm how to submit the contribution log. |
| Presentations | Thu-Fri 17-18 Dec | All five present (attendance is mandatory) |

Weekly meetings are about 10 minutes online. Explain the case and the progress in non-technical terms and focus on decisions, risks and next steps, not KNIME troubleshooting. Confirm the time slots in Canvas. Agree who attends each meeting; at least one person must attend.

## 2. Responsibility

The whole team is responsible for the whole project. Each of us, Omer Ammo, Emeric Bouchot, Leonardo Ghiotto, Leonardo Piazza and Ghassan Soukieh, is responsible for the analysis, the KNIME workflows, the dashboards, the report and the presentation. Everyone must understand every part and be able to explain it, because the course checks each person's own contribution and everyone presents.

- Decisions about the analysis, the KNIME design and the dashboard content are made by the team.
- At the start of each week the team shares out the week's tasks. Whoever does a task writes it in the contribution log, and someone else checks it.
- Everyone works across the project, not in one area only, and reads and comments on all results and on the whole report.
- The contribution log lists where each person starts. It does not limit what anyone does.

### Working independently

Each workflow starts from a file that already exists in `data/processed/`, so nobody has to wait for anyone else. Everyone has two branches, one for their workflow and one for their write-up. The workflow branches:

| Workflow | Reads | Writes | Workflow branch | Starts with (proposed) |
|---|---|---|---|---|
| 01 Shot extraction | the 380 raw event files, `matches.csv` | `shots_clean.csv` | `wf01-shot-extraction` | Omer Ammo |
| 02 Features | `shots_clean.csv` | `shots_features.csv` | `wf02-features` | Emeric Bouchot |
| 03 Modelling | `shots_features.csv` | `xg_predictions.csv` | `wf03-modelling` | Leonardo Ghiotto |
| 04 Evaluation | `xg_predictions.csv` | evaluation tables and figures | `wf04-evaluation` | Leonardo Piazza |
| 05 Team level | `shots_features.csv`, team and match tables, final table, odds | `team_xg_table.csv` | `wf05-team-level` | Ghassan Soukieh |

Write-up branches:

| Branch | Holds | Starts with (proposed) |
|---|---|---|
| `report01-problem-and-data` | Report sections 1-2, the data text, about 2 slides, and the plan and contribution log (committed first) | Omer Ammo |
| `report02-preparation` | Report section 3, about 2 slides | Emeric Bouchot |
| `report03-modelling` | Report sections 4-5, about 2 slides | Leonardo Ghiotto |
| `report04-evaluation` | Report section 8, about 2 slides | Leonardo Piazza |
| `report05-team-results` | Report sections 6, 7 and 9, about 2 slides | Ghassan Soukieh |

Rules that keep the work independent:
- The CSV files in `data/processed/` are the fixed inputs. Do not change their columns without telling the team.
- When you rebuild a workflow, write its output to a new file name first, compare it with the existing file and replace the old file only when they match.
- Edit only your own workflow file. If you find a problem in someone else's workflow, tell them. KNIME workflow files cannot be merged in git, so two people editing one file causes conflicts.
- Each person builds their dashboard page inside their own workflow, from that workflow's own output.
- Write your report section in its own file under `report/drafts/` and your slides in their own file under `slides/`, so that two branches never edit the same file. In week 4 the sections are merged into `report/report.md` and the slides into one deck.
- Create your branches from `main` (for example `git switch -c wf02-features`), push them (`git push -u origin wf02-features`) and open a pull request when a piece is done. Check that everyone can push: the repository owner adds the others as collaborators.
- Week 4 assembly uses the same branches, after you merge `main` into your branch so it has everyone's work: Leonardo Ghiotto adds the final dashboard and the how-to-run README on `wf03-modelling`, Leonardo Piazza edits the final report on `report04-evaluation` and Ghassan Soukieh assembles the deck on `report05-team-results`.

## 3. Weekly plan

### Week 3: 30 Nov-6 Dec (build)

Goal: all workflow parts exist and run, every person has built a first dashboard page, and everyone understands the whole workflow chain.

- Meeting 2: short update on progress, risks and next steps.
- Wed 2 Dec: workflow walkthrough (about 90 minutes). Everyone opens every workflow and understands what it does.
- Recover or rebuild the two blank workflows (features and evaluation) and check that their outputs match the existing results.
- Evaluation: add a baseline comparison and a way to show uncertainty (course requirement, Lecture 10). The team chooses the method.
- Make your own workflow run on any computer: replace the file paths from one person's computer with relative paths or bundled data.
- Work through the four research questions together, so that everyone can explain each result.
- Dashboards: agree page names and layout, set up one empty final dashboard and let everyone build a first page.
- Problem and data: write success criteria, constraints, risks, missingness and bias, and document the sources of the external data (the odds columns and the final table).
- Report: update the sections with the new results, start the plain-language edit, remove statements that disagree with each other and check the word count.
- Slides: agree the story and who presents which part.
- Contribution log: everyone confirms the plan and writes their week 3 entries.

Checkpoint, Sun 6 Dec: the workflows run, first dashboard pages exist and everyone has opened every workflow.

### Week 4: 7-13 Dec (integrate and finish)

Goal: one final dashboard, a final report, slides, a clean-run test and a submission package.

- Meeting 3: short update on progress, risks and next steps.
- Integrate all dashboard pages into one dashboard and run it from a clean start.
- Test the whole workflow package on another computer and write a short how-to-run README.
- Finish the report: everyone reads it and sends comments by Wed 9 Dec, then edit for plain language, 2,000-5,000 words, references and consistent numbers, and export the final PDF.
- Slides: everyone prepares about 2 slides, assemble the deck and rehearse on Fri 11 Dec and Wed 16 Dec.
- Contribution log: everyone completes their entries and checks each other's.
- Sat-Sun 12-13 Dec: final check and Canvas package.

Checkpoints:
- Wed 9 Dec: one integrated dashboard, all report sections drafted and comments sent.
- Fri 11 Dec: freeze. The report is edited, the clean-run test has passed, the slides are drafted, the log is complete and the first rehearsal is done.

### Submission and presentations

- Deadline Mon 14 Dec 23:59, aim for Sun 13 Dec evening: submit the report (PDF) and the KNIME workflow with dashboards on Canvas, and check how to submit the contribution log. One person uploads; everyone checks the final files first.
- Wed 16 Dec: final rehearsal.
- Thu-Fri 17-18 Dec: presentations. All five attend and present.

## 4. Working rules

- Work on your own branches (names in section 2), make small commits under your own name and merge into `main` through a pull request after another team member has reviewed it.
- Update the contribution log weekly, not at the end.
- AI tools may be used only for language, grammar, spelling and presentation (course rule). The analysis, the KNIME design and the dashboard content are our own work. Record any AI use in the contribution log.
- If you are stuck for more than 30 minutes, ask in the group chat. For KNIME problems use the course's technical-support sessions. The weekly meeting is for progress, decisions and risks.
