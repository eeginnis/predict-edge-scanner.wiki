# Research Limitations and Disclaimer

Predict Edge Scanner is experimental research software.

## Current Data Limitations

The first v3.22 controlled experiment contained only seven independent settlement targets, all from the same day. Multiple contract rows shared settlement events, so raw row counts substantially exceeded the number of independent predictive events.

Results from such a sample are useful for development and hypothesis testing but are not sufficient to establish production-grade calibration or reliability.

## Model Limitations

Initial results suggest probability recalibration may be worth further testing. The tested signed strike-distance feature did not demonstrate incremental predictive value beyond recalibration in the first controlled ablation.

Future unseen data can change either conclusion.

## Backtest Limitations

Historical testing can be affected by sample selection, changing market conditions, API behavior, spread/execution assumptions, and repeated model iteration. Chronological holdouts reduce some risks but do not eliminate them.

## Probability Is Not Certainty

A predicted or market-implied probability is not a guarantee. A 95% estimate can still lose, and a small sample cannot demonstrate precise calibration at extreme probability levels.

## Paper Trading Before Deployment

Prospective paper trading is intended to evaluate frozen rules on new observations before any consideration of live use.

## No Automated Real-Money Trading

The current project does not claim a validated real-money automated trading system. High-confidence action logic remains disabled during the current research phase.

## Educational and Research Use

Documentation and research outputs describe software behavior and experimental methodology. They should not be treated as individualized financial advice or a promise of trading performance.
