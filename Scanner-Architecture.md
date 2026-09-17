# Scanner Architecture

Predict Edge separates observation, independent reference capture, storage, research, and validation.

## Data Flow

```text
Prediction Market API              Independent ETH API
        |                                  |
        v                                  v
 Contract discovery                 ETH reference
        |                                  |
        +----------------+-----------------+
                         |
                         v
                Predict Edge Scanner
                         |
                +--------+--------+
                |                 |
                v                 v
          Browser Storage    External Archive
                |                 |
                +--------+--------+
                         |
                         v
                  Frozen Dataset
                         |
                         v
             Controlled Validation
```

## Market Observations

Captured fields can include contract title, symbol, target time, direction, strike, YES bid/ask, probability, spread, quote validity, phase, and model/data eligibility.

The scanner percentage is treated as **market-implied probability**, not independent model confidence.

## Independent ETH Reference

The ETH reference is captured independently of the prediction contract. Stored information can include price, bid, ask, API timestamp, fetch timestamp, age, source, and validity.

Settlement ETH used to label a historical outcome must never be leaked into features for a prediction made before that settlement.

## Lifecycle

Observations are classified as PRE, TARGET, or POST relative to settlement. Predictive research uses valid PRE observations at controlled horizons. POST data can help reconstruct outcomes but cannot be used as a pre-settlement feature.

## Data Gate

`TRAINING READY` means an observation passed dataset eligibility checks. It is **not** a trade recommendation.

## Storage Layers

- **Live History:** recent operational contract observations.
- **Dedicated ETH History:** independent reference snapshots.
- **External Archive:** supplemental append-oriented preservation of newly captured records.

These sources must be reconciled deliberately before constructing a research dataset.

## Production vs Research

Production remains **v3.21.2**. v3.22 is a research track and currently does not replace the production prediction path.
