# Live Capture and Dataset

Live Capture preserves what was observable before settlement so later research can avoid future-information leakage.

## Captured Information

Records can include capture time, contract/symbol, target, strike, direction, market probability, bid/ask/spread, phase, minutes to target, ETH reference and age, quote validity, data-gate status, and later settlement information when available.

## Lifecycle Phases

- **PRE:** before target; primary predictive-research source.
- **TARGET:** at or very near target; useful for labeling/reconstruction but handled carefully.
- **POST:** after target; useful for lifecycle/outcome reconstruction, not pre-settlement features.

## Controlled Horizons

Current research horizons are T−30, T−15, T−10, and T−5 minutes, with a tolerance of **±1.5 minutes**.

The controlled sampler keeps one nearest observation per:

```text
settlement target + horizon + contract symbol
```

This prevents repeated captures of one contract from masquerading as independent observations.

## Independent Settlement Targets

Multiple strikes sharing one target can create many contract observations but only one underlying settlement event. Therefore:

```text
contract observations != independent settlement targets
```

Validation splits must group by settlement target.

## Browser Storage

Production Live History is capped at approximately **2,000 observations**. New rows can replace older rows in this rolling browser view. Dedicated ETH history is maintained separately and can contain more references.

## External Archive

New `LIVE_HISTORY` and `ETH_REFERENCE` records can be submitted to the external archive. Deterministic identifiers prevent exact duplicate payloads from being appended repeatedly.

The archive supplements browser storage; it is not a guaranteed lossless queue because missed writes are not automatically retried.

## Frozen Research Datasets

Experiments should use frozen exports with an export timestamp, dataset counts, SHA-256 checksum, and the exact research script/methodology. This makes comparisons reproducible while live capture continues changing the operational dataset.

## Synthetic Data

Synthetic tests must remain isolated and must never enter genuine training or validation datasets.

## Useful Dataset Growth

The objective is not merely more rows. Valuable growth means more independent settlement times, more days and market conditions, valid controlled-horizon observations, and reliable independent ETH references.
