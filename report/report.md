# Beyond the Scoreline: An Expected Goals Model for the 2017/18 Premier League

Course Project, Project 3: Football Analytics

Jönköping University

Group of 6 Students

Framework: CRISP-DM

Tool: KNIME Analytics Platform

## Abstract

Football match results are influenced by chance, individual performances and a small number of goals. This means that final goals and league points can provide a noisy view of team performance. This project develops an Expected Goals model for the 2017/18 English Premier League using event data from Wyscout. The data contain 643,150 on-ball events from 380 matches. The analysis converts shot position and shot context into a probability that a shot becomes a goal. It also compares this probability with actual goals, final league points and bookmaker market expectations.

The project follows CRISP-DM in KNIME. A total of 8,881 shots are identified and 988 are goals. The data are divided chronologically, with 5,921 shots from gameweeks 1 to 25 used for training and 2,960 shots from gameweeks 26 to 38 used for testing. Distance to goal and visual goal angle are the main geometric features. Header, penalty and direct free kick indicators describe shot context. A full logistic regression model achieves a test ROC-AUC of 0.784, compared with 0.765 for the geometric baseline and 0.761 for a random forest.

The full logistic regression also produces the best probability calibration, with a Brier score of 0.0859 and a log loss of 0.2974. When the selected model is applied to every shot, the resulting Expected Goal Difference explains 81.5 percent of the variation in final league points. The result is stronger than a simple explanation based on isolated goals and is consistent with a separate bookmaker benchmark. The findings support the use of Expected Goals as an additional decision tool for recruitment, tactical evaluation and team performance review.

## 1. Introduction and business understanding

Professional football clubs need to evaluate performance without overreacting to short match results. A team may create many good chances and lose a match to a deflection or an excellent save. It may also score from a difficult opportunity and appear to have performed better than the pattern of play suggests. Final scores and league points are therefore important outcomes, but they do not always describe the quality of the chances created.

The central business question is whether chance quality provides a more stable description of performance than actual goals. This question is relevant to coaches, technical directors and recruitment staff. Coaches can use it to compare tactical processes across matches. Technical directors can use it to distinguish persistent team strengths from random finishing. Analysts can use it to assess whether a team is creating enough dangerous shots or conceding too many valuable attempts.

The project does not attempt to explain every pass or possession. The Wyscout event records provide individual actions rather than complete sequences of play. The formal objective is therefore limited to shot actions. The team-level research uses total shots, shots conceded and the probability of scoring each shot.

Four research questions guide the work.

RQ1 asks how shot location and shot context affect the probability of scoring. RQ2 asks whether a simple logistic model or a more flexible random forest produces better predictions and probabilities. RQ3 asks whether team Expected Goal Difference explains final league points. RQ4 asks whether differences between actual goal difference and Expected Goal Difference reveal meaningful finishing or defensive patterns.

The following hypotheses are tested.

H1 is that distance and visible goal angle explain most of the variation in scoring probability. H2 is that a random forest will not improve enough over logistic regression to justify additional complexity. H3 is that Expected Goal Difference explains more of the final standings than raw goal variation alone. H4 is that the difference between actual and expected performance identifies teams that may be benefiting from or suffering from unusual season-level outcomes.

The final solution is a shot probability model, team-level summaries and a set of KNIME dashboards. The dashboards show model comparison, calibration, league points against Expected Goal Difference and comparison with market expected points.

## 2. Data understanding

The main source is the Wyscout 2017/18 Premier League event dataset published for research. It contains 643,150 on-ball events across 380 matches. Each event has a match identifier, team identifier, player identifier, time, pitch position and a set of outcome tags. The raw data are divided into one event file per match and are supported by tables for matches, teams, players, substitutions and tag definitions.

The event coordinates use a 100 by 100 pitch representation. The x coordinate runs from the team own goal toward the opponent goal. The y coordinate runs across the pitch. In this project, these coordinates are converted to metres using an approximate pitch size of 105 metres by 68 metres. This makes distance and angle calculations easier to interpret.

The raw dataset is complemented by two external sources. The first is the official Premier League final table for 2017/18, containing goals, goals conceded, goal difference and final points for all 20 teams. The second is historical pre-match closing odds from football-data.co.uk. The betting odds provide an independent market view of team strength. This external benchmark is not used as a training feature. It is used only to assess and contextualize the event-based model.

### 2.1 Shot extraction

A shot is not limited to one event category. Regular shots have event identifier 10 and sub-event identifier 100. Penalties and direct free kicks are stored as free kick events with sub-event identifiers 35 and 33. The workflow includes all three categories.

This produces 8,881 shots. It includes 988 goals and 7,893 non-goals. The overall goal conversion rate is therefore 11.12 percent. The same data also contain 29 own goals and one omitted shot event that must be handled separately.

The target variable is goal or not goal. Tag 101 marks a goal. Tag matching uses complete tag boundaries, since 101 is not the same as longer tags such as 1101. Tag 102 represents an own goal and is not included in the attacking shot model.

The project reconciles its shot count with the official season totals. The matches table records 1,018 goals. The extracted shot events contain 988 goals, while 29 own goals are recorded on defensive actions. A further goal is missing from the shot event stream. It occurred in the Chelsea versus Manchester City match on 30 September 2017 and was recorded on a goalkeeper Save attempt event rather than as an attacking shot. Adding 988 goals, 29 own goals and the missing event produces 1,018 goals and reconciles the event data with the official record.

This reconciliation is important because a goal count cannot be assumed to equal a shot count. A model built directly from raw event categories could otherwise undercount the complete season.

### 2.2 Data quality and limitations

The event dataset has several limitations. Coordinates describe the location of an action but do not identify every defender, goalkeeper position or defensive body. Shot end coordinates are not reliable features because they contain placeholders for many shots. Goal mouth tags occur after the shot and describe the outcome. They cannot be used as predictors because they would introduce data leakage.

The Wyscout tags also contain outcome information that is not suitable for a prediction model. Accurate, off target and goal mouth placement are post-shot variables. These variables are useful for descriptive analysis, but they are not available when the probability of a future shot must be estimated. They are excluded from the feature set.

The 2017/18 season is a limited single-season sample. Teams may change form, and one season contains a small number of penalty and header observations relative to open-play shots. The model does not distinguish individual stadium dimensions. The approximate 105 metre by 68 metre pitch is used consistently for every match.

## 3. Data preparation

The first preparation step combines all 380 event files into one 643,150 row table. The workflow selects the three shot categories and removes rows that do not represent an attacking shot. Regular shot tags, penalty tags and direct free kick tags are retained.

The binary target column is created by matching tag 101 against the complete tag string. The target is one for a goal and zero for every other shot. Own goals are removed from the shot training set.

The workflow transforms the normalized percentage coordinates into metres based on a standard 105 × 68 metre pitch:

$$x_{\text{m}} = x_{\text{start}} \times 1.05, \qquad y_{\text{m}} = y_{\text{start}} \times 0.68$$

The Euclidean distance to the goal center ($\text{dist}_{\text{goal}}$, corresponding to `dist_goal_m`) at $(105, 34)$ is calculated from these metric coordinates:

$$\text{dist}_{\text{goal}} = \sqrt{(105 - x_{\text{m}})^2 + (34 - y_{\text{m}})^2}$$

The visual goal angle subtended by the goal posts (located at $y_1 = 30.34\text{ m}$ and $y_2 = 37.66\text{ m}$ across the width axis at the goal line $x = 105\text{ m}$) indicates how wide the goal appears from the shot position:

$$\theta = \left| \arctan\left(\frac{37.66 - y_{\text{m}}}{105.001 - x_{\text{m}}}\right) - \arctan\left(\frac{30.34 - y_{\text{m}}}{105.001 - x_{\text{m}}}\right) \right| \times \frac{180}{\pi}$$

where $105.001\text{ m}$ serves as a numerical stabilizer to prevent division by zero for attempts occurring directly on the goal line.

The data preparation stage also creates five context features. Is_header indicates tag 403. Is_left_foot indicates tag 401 and is_right_foot indicates tag 402. Is_penalty and is_free_kick indicate the relevant sub-event identifiers. For the selected logistic model, header, penalty and free kick flags are included.

Left foot and right foot indicators are not included in the final model. Header, left foot and right foot categories are close to mutually exclusive, so their simultaneous inclusion can create unstable coefficient estimates. Excluding the foot variables avoids unnecessary collinearity. The excluded variables do not enter the target or probability calculation.

The event data are joined with match gameweek information. A chronological split is created without shuffling individual shots. Gameweeks 1 to 25 contain 5,921 shots and 646 goals. Gameweeks 26 to 38 contain 2,960 shots and 342 goals. This split prevents a future match from influencing the training model.

## 4. Formalisation and analytical method

The business problem is formalised as a supervised binary classification task. The input is a shot or set of shots. The target is whether the shot becomes a goal. The output is a probability between zero and one.

Three models are compared.

Model 0 is a geometric baseline using distance and visual angle. Model 1 is a full logistic regression using distance, angle, header, penalty and direct free kick indicators. Model 2 is a random forest using the same feature set as Model 1.

Logistic regression is appropriate because the target is binary and the result is a probability. The selected implementation uses an Iteratively Reweighted Least Squares solver. The coefficients describe the effect of each feature on the probability of a goal. The random forest uses 100 trees, a maximum depth of eight and a minimum child node size of 30.

The model quality is assessed on the chronological test set. Accuracy is not treated as the main metric because 88.45 percent of test shots are non-goals. A model that always predicts no goal would have high accuracy while providing no useful chance quality information.

ROC-AUC measures how well the model distinguishes goals from non-goals. Probabilistic calibration and sharpness are evaluated using the Brier score, defined as the mean squared error between predicted probability $P_i$ and the binary realization $y_i \in \{0, 1\}$ (Brier, 1950):

$$\text{BS} = \frac{1}{N} \sum_{i=1}^N (P_i - y_i)^2$$

Log loss (binary cross-entropy) additionally penalises overconfident incorrect probabilities:

$$\text{LogLoss} = -\frac{1}{N} \sum_{i=1}^N \Big[ y_i \ln(P_i) + (1 - y_i) \ln(1 - P_i) \Big]$$

The calibration curve (reliability diagram) compares average predicted probability within quantile bins against the observed empirical goal rate.

The project also aggregates the selected model predictions by team:

$$\text{xGD} = \text{xG}_{\text{for}} - \text{xG}_{\text{against}}$$

Performance residuals decompose team deviation into offensive and defensive components:

$$\text{Residual}_{\text{finishing}} = \text{GF} - \text{xG}_{\text{for}}$$

$$\text{Residual}_{\text{defending}} = \text{xG}_{\text{against}} - \text{GA}$$

$$\text{Residual}_{\text{net}} = \text{GD} - \text{xGD} = \text{Residual}_{\text{finishing}} + \text{Residual}_{\text{defending}}$$

Finishing difference (`finishing_diff`) is actual goals scored minus xG for. A positive value indicates that a team scored more goals than its chance quality predicted. A negative value indicates a conversion deficit. Defensive difference (`defending_diff`) is xG against minus actual goals conceded. A positive value indicates goals prevented beyond the model expectation. The net residual (`net_residual`) combines these two components.

## 5. Predictive results

The geometric baseline produces a test ROC-AUC of 0.765. Adding shot context raises the full logistic regression result to 0.784. This supports H1 because shot location is already strong, while context contributes a measurable improvement. The visual angle and penalty indicator capture factors that distance alone does not fully represent.

The random forest reaches a test ROC-AUC of 0.761, below the full logistic regression. It also has a Brier score of 0.0868 and a log loss of 0.2994. The full logistic regression has a Brier score of 0.0859 and a log loss of 0.2974. The full logistic regression therefore performs better on discrimination and probability quality.

The full logistic regression coefficients support the interpretation of the model. Greater distance lowers the chance of a goal. A wider visual angle raises the chance. A header is less likely to score than a foot shot at a similar position. A penalty is highly likely to score compared with an open-play shot. Direct free kicks have a positive but uncertain effect in the test data.

The calibration results show that the full logistic regression is closely aligned with observed goal frequencies at common probability levels. Across over 95 percent of test shots, the difference between predicted probability and observed conversion rate is limited to approximately one percentage point in the main low probability bins. Predictions at high probability levels are based on smaller samples and are less stable.

These results confirm H2. The random forest does not provide a practical benefit over the simpler logistic model. The logistic model is easier to explain to coaches and decision makers, and it provides calibrated probabilities with better evaluation scores.

### Figure 1. Model discrimination

The figure compares ROC curves for all three models on the 2,960-shot test set.

![ROC comparison](figures/fig1_roc_comparison.png)

The full logistic regression curve is above the random forest over much of the useful range. The improvement over the geometric baseline is modest, which means that distance and angle remain the dominant information.

### Figure 2. Probability calibration

The calibration figure compares empirical goal rates with predicted probabilities.

![Calibration curve](figures/fig2_calibration_curve.png)

The full logistic regression follows the diagonal closely in the more populated probability ranges. The random forest curve is less consistently aligned and has a worse Brier score.

## 6. Team-level findings

The champion logistic model is retrained on the training partition and applied to all 8,881 shots from the 2017/18 season. This is a full-season model application rather than a second test of match outcomes. The predicted probabilities are aggregated by team.

The strongest relationship in the team analysis is between final points and Expected Goal Difference. The Pearson correlation is 0.903, with an R-squared value of 81.5 percent and a two-tailed p-value below 0.001. This result is consistent with H3. Chance quality explains more than four fifths of the variation in league points across the 20 clubs.

Actual goal difference has a higher correlation with points because goal difference and points are measured from the same recorded outcomes. The relevant value of xGD is not that it must be more accurate than actual goal difference. Its value is that it describes performance earlier and separates chance quality from actual conversion. It is a useful management indicator for long-run evaluation.

### Figure 3. League points against Expected Goal Difference

The scatter plot compares final points with xGD and includes a fitted trend line.

![Points vs xGD](figures/fig3_points_vs_xgd.png)

Manchester City is the clearest positive outlier because the club creates very large positive attacking and defensive margins. Manchester United and Tottenham also combine high points with strong positive xGD. Crystal Palace has a positive xGD but a lower league points total, while Southampton and West Bromwich Albion have xGD values that do not match their final positions.

The most important team residuals are summarised below (see Appendix B for the complete 20-club table).

| Team | Actual points | GF | xG for | GA | xG against | GD | xGD | Net residual |
|---|---|---|---|---|---|---|---|---|
| Manchester City | 100 | 106 | 77.0 | 27 | 24.3 | 79 | 52.6 | 26.4 |
| Manchester United | 81 | 68 | 57.7 | 28 | 44.6 | 40 | 13.1 | 26.9 |
| Tottenham | 77 | 74 | 64.8 | 36 | 37.3 | 38 | 27.5 | 10.5 |
| Liverpool | 75 | 84 | 66.0 | 38 | 29.9 | 46 | 36.0 | 10.0 |
| Chelsea | 70 | 62 | 56.9 | 38 | 37.2 | 24 | 19.7 | 4.3 |
| Burnley | 54 | 36 | 40.6 | 39 | 55.0 | -3 | -14.5 | 11.5 |
| Crystal Palace | 44 | 45 | 52.6 | 55 | 47.8 | -10 | 4.8 | -14.8 |
| Southampton | 36 | 37 | 44.6 | 56 | 50.3 | -19 | -5.7 | -13.3 |
| West Bromwich Albion | 31 | 31 | 39.9 | 56 | 47.6 | -25 | -7.7 | -17.3 |

Manchester United has a positive net residual of 26.9. This is supported by both attacking and defensive contributions. The club scored about 10.3 goals more than its xG for and conceded about 16.6 fewer goals than xG against predicted. The event data show a strong positive residual but cannot identify exactly how much of this came from a goalkeeper or a particular tactical block.

Burnley has a positive net residual of 11.5. The club conceded 39 goals despite an xG against value of 55.0. The defensive residual is therefore large and positive. Burnley also scored fewer goals than its own xG for. The season is consistent with H4, as the team over-performed in goal difference despite having negative xGD.

Crystal Palace has a negative net residual of 14.8. The club produced 52.6 xG for but scored 45 goals. The defensive side also conceded 55 goals from 47.8 xG against. Both attacking and defensive residuals are negative.

Southampton has a negative net residual of 13.3. The club generated 44.6 xG for but scored 37 goals. Its xG against was 50.3, while it conceded 56 goals. These results indicate that chance quality was closer to mid-table performance than the final 36 points suggest, although the residual should not be interpreted as proof of tactical competence or individual blame.

Watford and West Bromwich Albion also have negative net residuals. Their actual goal difference is substantially worse than the expected result. This does not prove that conversion or goalkeeping will continue to be poor. It shows where the team differed from the chance-based expectation during this particular season.

### 6.1 External market benchmark

Closing bookmaker odds $(O_H, O_D, O_A)$ from football-data.co.uk are transformed into fair probabilities by removing the bookmaker overround (margin):

$$\pi_k = \frac{1}{O_k}, \qquad S = \sum_{j \in \{H, D, A\}} \pi_j, \qquad P_k = \frac{\pi_k}{S}$$

Match expected points ($\text{xPts}$) are computed using standard league points weighting:

$$\text{xPts}_{\text{Home}} = 3 P_H + 1 P_D, \qquad \text{xPts}_{\text{Away}} = 3 P_A + 1 P_D$$

Summing home and away expected points across all 38 fixtures yields the season-long market expectation $\text{xPts}_{\text{market}}$ (corresponding to `market_xPts`) for each club.

The model's xGD is strongly associated with market expected points. The Pearson correlation is 0.944, and the R-squared value is 89.1 percent. This benchmark is useful because betting markets provide an independent estimate based on a wide range of information before the final outcomes are known.

The market assigns Burnley 38.9 expected points, compared with 54 actual points. It assigns Southampton 51.6 expected points, compared with 36 actual points. These differences support the residual findings. Burnley performed above its model and market expectations, while Southampton performed below them.

### Figure 4. Model results against market expected points

The scatter plot compares xGD with market expected points.

![xGD vs market odds](figures/fig4_xgd_vs_market_odds.png)

The close alignment confirms that the event-based model captures patterns also reflected in independent market expectations. It does not prove that the model caused market prices or that market prices are always correct.

## 7. Dashboard and practical findings

We used KNIME to move the analysis from raw event files to a presentation that a football decision maker can read. The workflow is divided into stages for shot extraction, feature calculation, model testing and team aggregation.

The outputs are connected as dashboards. One view compares the three models. Another compares predicted probabilities with actual goal frequencies. A team view brings together goals, xG, goals conceded, xG against and final points. The market comparison provides an external reference.

The model comparison uses ROC-AUC to rank goals against non-goals. A value of 1.0 gives perfect separation and 0.5 is no better than chance. The selected model scores 0.784. This is an improvement over chance, not a statement that 78.4 percent of shots are classified correctly.

The calibration view asks whether a 20 percent probability corresponds to roughly 20 goals per 100 similar shots. Brier score measures average probability error. Log loss additionally penalises very wrong probabilities. The full logistic regression performs better on both measures.

We found that the simpler model was more appropriate. The random forest did not improve the test result or provide a clear benefit for coaches. The logistic model makes the role of distance, angle and shot type easier to explain.

For practical use, a club should not evaluate a team only by goals scored or goals conceded. A coach can use xG for to consider whether attacking plans create chances from good positions. A coach can use xG against to consider the defensive areas and situations that are giving opponents valuable shots. A technical director can use xGD and the residual table to identify where a season differs from the chance-based picture.

The Burnley and Manchester United residuals deserve attention because they combine different signals. Burnley had negative xGD but positive final points and a large defensive residual. Manchester United had positive attacking and defensive residuals. Neither result proves that one player or tactical action caused the whole difference. It suggests that further investigation is needed before making a recruitment or staffing decision.

These findings are screening tools, not complete football decisions. The dashboards should be discussed together with injuries, match context, player tracking and coaching information that are not in this event dataset.

## 8. Evaluation and limitations

The model is strongest for the many open-play shots with a probability below 40 percent. Common chances are represented by enough observations to support a stable estimate. Rare situations, including penalties and very close shots, contain fewer examples and therefore show more variation. The calibration table indicates that bins with fewer than 50 shots can deviate from the diagonal because of small sample noise.

The event data do not contain continuous player positions or freeze-frame information. We therefore cannot observe defender pressure, goalkeeper starting position or the exact position of blocking bodies. Stadium dimensions are approximated by the same 105 metre by 68 metre pitch for all matches. Shot trajectory and goal mouth placement are deliberately excluded because they occur after the shot and could reveal its result to the model.

Team aggregation uses the champion model on all 8,881 shots. This gives a useful season summary, but it is not the same as an independent team prediction. The chronological test set remains the main out-of-sample evidence of model quality. A later-season or cross-season test would be needed before making firm predictions for a new season.

The correlation analysis is based on only 20 clubs. One or two extreme teams can influence the result considerably. Pearson correlation also describes association, not cause. Team strength, match tactics, red cards and injuries can affect both points and chance quality. A high correlation should therefore support further analysis rather than be presented as proof.

The bookmaker comparison has a similar limitation. Closing odds include more information than an event model using one season. They are an independent market benchmark, but not a completely correct or unbiased view of team strength. We used them to test whether the event model and market consensus point in the same direction.

We would improve the next version by validating the model on a later season. Defender location, goalkeeper position and shot velocity would add physical context if available. A deployed version could update team xG after each match and compare home and away performance or different match periods. Recruitment analysis could combine xG with passes, carries and defensive actions for comparable roles. It should be tested on later seasons before supporting a player signing.

The KNIME workflow should continue to reject outcome variables as predictors, verify goal reconciliation, preserve the chronological split and display sample sizes. These checks protect users from a technically complete dashboard that produces misleading decisions.

## 9. Conclusion

This project uses Wyscout event data and external league and market data to estimate the quality of Premier League shots. It extracts 8,881 shots and creates a probability model for scoring. The full logistic regression is the preferred model because it provides the best discrimination and calibration among the compared options.

Looking across the team results, distance and angle explain much of the goal probability. Penalties, headers and direct free kicks add some context, but they do not replace the importance of the shot position.

At team level, Expected Goal Difference explains 81.5 percent of variation in final points. The residual analysis identifies teams that achieved strong or weak results compared with the quality of their chances. Burnley is a positive residual example, while Crystal Palace, Southampton and West Bromwich Albion are negative residual examples.

The external betting benchmark provides independent support for the model. The high correlation between xGD and market expected points suggests that event data capture meaningful team strength. In our view, the main value is not to predict every result. It is to provide an additional, explainable measure of chance quality.

The result is a repeatable process rather than a claim that xG explains every unusual season. Its strongest contribution is to separate performance from the final goal count and identify cases that need further investigation.

## Appendix A: CRISP-DM reflection

CRISP-DM provided a practical structure for moving from a broad football question to a verified KNIME workflow. The phases were connected. Decisions in one phase created requirements for the next, and later results sometimes led us back to earlier assumptions.

### Business understanding

We began with the problem of judging team performance in a sport where goals are uncommon. The stakeholders were coaches, technical directors and analysts. We converted this business problem into four measurable questions concerning shot quality, model choice, team xGD and season residuals.

This phase also set boundaries. The available event data describe individual actions, not complete possessions. We therefore did not attempt to model passing sequences. We focused on shots and the locations and contexts in which they occur.

### Data understanding

The raw Wyscout events initially showed a goal total that did not match the official match record. Our inspection found 988 goals in shot events, 29 own goals and one missing attacking shot. The reconciliation to 1,018 goals guided the quality checks in the extraction workflow.

We also identified misleading fields. Shot end coordinates are placeholders in some rows, goal mouth tags describe the outcome after the attempt and goalkeeper save attempt events can contain goal tag 101. These findings helped us decide what could and could not be used as a predictor.

### Data preparation

The preparation workflow combines match event files and adds match and team information. It extracts regular shots, penalties and direct free kicks. It then converts coordinates to metres and calculates distance and visual angle. Header, penalty and direct free kick indicators are added, but post-shot outcome fields remain outside the model.

We chose a chronological split instead of mixing shots from every gameweek. Gameweeks 1 to 25 form the training set and gameweeks 26 to 38 form the test set. This decision reflected the need to measure future performance rather than test a model using data it had already seen.

### Modeling

Our first model used only distance and angle. We then compared a model with shot context and a random forest with the same features. This order allowed us to see whether additional information improved the result. It also made the final choice easier to defend. The full logistic regression was selected because it performed better on discrimination and probability quality and remained easier to explain.

The model was not chosen because it produced the largest number of correct labels. Accuracy was not a meaningful primary result while most shots are non-goals. We instead considered whether the model ranked shots correctly and whether its probabilities matched observed frequencies.

### Evaluation

The team review used ROC-AUC, Brier score, log loss and calibration curves on the held-out test period. We then aggregated predictions to team level and compared xGD with final points. Residuals were treated as reasons to investigate teams, not as individual judgments.

The external bookmaker odds gave us a second source. The strong relationship between xGD and market expected points supported the event model, but the difference between them remained informative for Burnley and Southampton.

### Deployment

The fifth KNIME stage combines offensive and defensive xG, links team identities, joins official standings and creates the residual fields. The final dashboard views present model comparison, calibration, team performance and market context.

For a non-technical audience, dashboard labels explain what each chart measures and why it is useful. The KNIME stages still allow the result to be traced back to the raw data.

### Reflection

CRISP-DM helped us move from a broad topic to a defined football decision problem. It made data quality work visible before the model was built. It also encouraged evaluation after modelling and reconsideration of the solution after the team-level results.

The main lesson was that a report should explain how a result should be used, what it cannot prove and what should be checked before action. Uncertainty and limitations are therefore present throughout the report.

## Appendix B: Full 20-team Premier League Expected vs. Actual Master Table

The table below compiles the complete 20-team dataset generated by the KNIME deployment workflow, combining official standings, expected goal metrics, decomposed residuals, and external market expected points:

| Pos | Team | Pts | Market xPts | Market Diff | GF | xG for | GA | xG against | GD | xGD | Finishing Diff | Defending Diff | Net Residual |
|:---:|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | Manchester City | 100 | 88.12 | +11.88 | 106 | 77.0 | 27 | 24.3 | +79 | +52.6 | +29.0 | -2.7 | +26.4 |
| 2 | Manchester United | 81 | 76.07 | +4.93 | 68 | 57.7 | 28 | 44.6 | +40 | +13.1 | +10.3 | +16.6 | +26.9 |
| 3 | Tottenham Hotspur | 77 | 76.83 | +0.17 | 74 | 64.8 | 36 | 37.3 | +38 | +27.5 | +9.2 | +1.3 | +10.5 |
| 4 | Liverpool | 75 | 76.89 | -1.89 | 84 | 66.0 | 38 | 29.9 | +46 | +36.0 | +18.0 | -8.1 | +10.0 |
| 5 | Chelsea | 70 | 75.91 | -5.91 | 62 | 56.9 | 38 | 37.2 | +24 | +19.7 | +5.1 | -0.8 | +4.3 |
| 6 | Arsenal | 63 | 68.97 | -5.97 | 74 | 65.7 | 51 | 44.7 | +23 | +21.0 | +8.3 | -6.3 | +2.0 |
| 7 | Burnley | 54 | 38.88 | +15.12 | 36 | 40.6 | 39 | 55.0 | -3 | -14.5 | -4.6 | +16.0 | +11.5 |
| 8 | Everton | 49 | 44.94 | +4.06 | 44 | 40.9 | 58 | 53.9 | -14 | -13.0 | +3.1 | -4.1 | -1.0 |
| 9 | Leicester City | 47 | 48.25 | -1.25 | 56 | 44.2 | 60 | 49.4 | -4 | -5.2 | +11.8 | -10.6 | +1.2 |
| 10 | Newcastle United | 44 | 43.24 | +0.76 | 39 | 45.8 | 47 | 56.6 | -8 | -10.8 | -6.8 | +9.6 | +2.8 |
| 11 | Crystal Palace | 44 | 43.77 | +0.23 | 45 | 52.6 | 55 | 47.8 | -10 | +4.8 | -7.6 | -7.2 | -14.8 |
| 12 | AFC Bournemouth | 44 | 41.78 | +2.22 | 45 | 45.1 | 61 | 62.4 | -16 | -17.3 | -0.1 | +1.4 | +1.3 |
| 13 | West Ham United | 42 | 42.90 | -0.90 | 48 | 42.3 | 68 | 57.8 | -20 | -15.5 | +5.7 | -10.2 | -4.5 |
| 14 | Watford | 41 | 42.00 | -1.00 | 44 | 46.8 | 64 | 51.2 | -20 | -4.3 | -2.8 | -12.8 | -15.7 |
| 15 | Brighton & Hove Albion | 40 | 38.74 | +1.26 | 34 | 39.7 | 54 | 54.8 | -20 | -15.0 | -5.7 | +0.8 | -5.0 |
| 16 | Huddersfield Town | 37 | 34.05 | +2.95 | 28 | 33.1 | 58 | 52.1 | -30 | -19.0 | -5.1 | -5.9 | -11.0 |
| 17 | Southampton | 36 | 51.62 | -15.62 | 37 | 44.6 | 56 | 50.3 | -19 | -5.7 | -7.6 | -5.7 | -13.3 |
| 18 | Swansea City | 33 | 35.81 | -2.81 | 28 | 34.1 | 56 | 58.4 | -28 | -24.3 | -6.1 | +2.4 | -3.7 |
| 19 | Stoke City | 33 | 39.05 | -6.05 | 35 | 39.3 | 68 | 61.9 | -33 | -22.6 | -4.3 | -6.1 | -10.4 |
| 20 | West Bromwich Albion | 31 | 39.72 | -8.72 | 31 | 39.9 | 56 | 47.6 | -25 | -7.7 | -8.9 | -8.4 | -17.3 |

## References

Brier, G. W. 1950. Verification of forecasts expressed in terms of probability. Monthly Weather Review, 78(1), 1–3.

Football-Data.co.uk (Buchdahl, J.). Historical betting data for the 2017/18 English Premier League. https://www.football-data.co.uk/

Lucey, P., Bialkowski, A., Monfort, M., Carr, P., & Matthews, I. 2014. “Quality vs Quantity”: Improved shot prediction in soccer using trackable data. 8th Annual MIT Sloan Sports Analytics Conference.

Pappalardo, L., Cintia, P., Rossi, A., et al. 2019. A public data set of spatio-temporal match events in soccer competitions. Scientific Data 6, 236.

Premier League official 2017/18 final standings. Data supplied in the project package.
