# Backtesting and Calibration

Predict Edge uses controlled chronological validation rather than random row splitting.

## Controlled Horizons

Research is evaluated independently at:

- T−30
- T−15
- T−10
- T−5

The nearest valid observation within **±1.5 minutes** is selected for each target, horizon, and contract symbol.

## Independence Rule

Different contracts sharing the same settlement target are correlated. Train/test splitting therefore occurs by complete settlement target:

```text
Earlier targets -> TRAIN
Later targets   -> HOLDOUT
```

A target is never partly in training and partly in holdout.

## Walk-Forward Validation

The current v3.22 benchmark uses expanding chronological windows. After a minimum training set is available, the next complete settlement target is treated as unseen. The training window then expands and the process repeats.

This better approximates how a future model would encounter new events than a random row split.

## Metrics

### Brier Score

Measures squared probability error. Lower is better.

### Log Loss

Penalizes confident incorrect probabilities heavily. Lower is better.

### Accuracy

Uses a classification threshold and is retained as a secondary diagnostic. Accuracy alone can hide poor probability calibration.

## Target-Balanced Evaluation

Metrics are calculated within each settlement target and then averaged across targets so a target with many strike contracts does not dominate the overall result.

## Calibration

Calibration asks whether events assigned a probability near `p` occur at approximately that frequency over genuinely unseen data.

Probability-band calibration should only be interpreted when enough independent settlement events exist. Many contract rows from a few targets are not sufficient.

## Leakage Prevention

The ETH observation used to determine the final YES/NO outcome is a **label source only**. It must not become an input feature for the earlier prediction being evaluated.

## Decision Standard

A candidate feature or calibration method should demonstrate improvement on later unseen settlement targets, not merely on the data used to design it. Feature selection against a tiny number of events is treated cautiously to reduce feature-fishing risk.
