# Contract and Probability Analysis

## Binary Outcomes

For an **ABOVE** contract:

```text
Settlement ETH > strike -> YES
Settlement ETH < strike -> NO
```

For a **BELOW** contract:

```text
Settlement ETH < strike -> YES
Settlement ETH > strike -> NO
```

Exact-boundary cases are handled separately rather than silently assigned YES or NO.

## Market Probability

YES bid, YES ask, midpoint, spread, and displayed probability describe the market state. A displayed percentage is market-implied probability, not a guarantee and not automatically an independently calibrated estimate.

## Strike and Event Independence

Different strikes at the same settlement time are distinct contracts, but if they share the same underlying settlement observation they are not independent predictive events. Research therefore tracks both contract rows and independent settlement targets.

## Signed Strike Distance

The initial v3.22 feature is direction-aware normalized strike distance.

ABOVE:

```text
(ETH now - strike) / strike
```

BELOW:

```text
(strike - ETH now) / strike
```

The first controlled ablation did **not** show incremental predictive value from this feature beyond probability recalibration. It remains experimental.

## Spread and Execution Context

Bid/ask spread is preserved because displayed probability and executable economics are not identical. A future paper-trading system should record the hypothetical entry price actually used rather than evaluating only a headline percentage.

## High Displayed Probabilities

A 90%, 95%, or 99% market probability is not assumed calibrated. High-confidence logic remains disabled until genuinely unseen outcomes provide sufficient calibration evidence.
