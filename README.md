# Marketing Mix Model Validation

This academic case study asks whether a marketing mix model can explain weekly patterns and generalize to later weeks. It follows the work from data checks to media transformations and a comparison of calendar specifications.

## Business Context

A fitted response curve may look plausible even when the model predicts poorly outside its fitting window. Chronological evaluation helps distinguish a useful signal from a specification that happens to fit a particular period. The project examines that distinction before using a model to inform spending decisions.

## Analytical Approach

The weekly ETL aligns input series and checks one-to-one joins before analysis. E6 represents carryover and saturation with adstock and Hill transformations in Robyn. E8 v1.1 uses Prophet to build calendar components inside the training window. The archive preserves code excerpts for each step, including temporal validation and convergence diagnostics.

## Historical Results and Limitations

In the later window used for both E7 and E8, E8 lowered weighted absolute percentage error. Its out-of-sample R² was negative, which limits the predictive case for the revised specification. E6 used a different test window, so its historical results do not support a direct ranking against that comparison.

The results describe predictive behavior on the historical split. They do not establish incremental media effects or support a budget recommendation.

## Repository Structure

- [Weekly validation, joins, and exploratory diagnostics](notebooks/01-weekly-eda-etl.ipynb)
- [E6 media transformations and time-based validation](notebooks/02-e6-media-transformations.ipynb)
- [E8 v1.1 Prophet calendar components](notebooks/03-e8-prophet-calendar.ipynb)

## Reproducibility and Attribution

The excerpts use Python and R, including [Robyn](https://facebookexperimental.github.io/Robyn/) and [Prophet](https://facebook.github.io/prophet/). Start with the ETL notebook before reading the two specification notebooks. The historical input data and environment are required to reproduce the analysis. The public archive excludes business-specific data, allocations, bootstrap routines, and historical commercial figures.
