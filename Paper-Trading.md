# Paper Trading

Paper trading is the next validation stage after the v3.22 research pipeline passes expanded-data checks. It uses no real money.

## Purpose

Backtests are historical. Paper trading tests a frozen decision rule prospectively on observations that were not available when the rule was chosen.

## Required Record

Every qualifying paper signal should be recorded automatically with enough information to reconstruct the decision, including:

- signal timestamp
- contract and symbol
- settlement target
- direction and strike
- controlled horizon
- ETH reference at decision time
- market probability
- research/model probability, when applicable
- hypothetical entry price
- spread/transaction assumptions
- eventual settlement result
- hypothetical P/L
- independent settlement-target identifier

## No Cherry-Picking

Once the paper-trading rule is frozen, every qualifying signal should be logged. A user should not select only attractive examples after seeing later information.

## Independent Events

Report both contract trades and independent settlement events. Ten contracts sharing one settlement target are not ten independent validations of model quality.

## High-Confidence Signals

The ≥95% category can be observed on paper before it is enabled for any real action. A 95% label should eventually be tested for calibration on genuinely unseen events rather than assumed correct.

## Evaluation

Paper-trading review should include:

- Brier score
- log loss
- calibration by probability band when counts permit
- win/loss counts
- hypothetical P/L after realistic entry assumptions
- performance by horizon
- performance by independent settlement target

## Current Status

Paper trading is planned but not yet treated as validated production behavior. Real-money automated trading is not supported by the current evidence.
