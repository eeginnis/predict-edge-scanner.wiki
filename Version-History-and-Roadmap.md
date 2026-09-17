# Version History and Roadmap

## v3.16 Research Foundation

Introduced controlled directional backtesting concepts, including T−5/T−10/T−15/T−30 horizons and chronological research workflows.

## v3.21 / v3.21.2 Production Pipeline

Current production generation includes:

- live contract discovery and capture
- independent ETH reference history
- lifecycle and data-gate diagnostics
- strike-aware dataset construction
- controlled sample construction
- dataset backup/export
- external archive integration
- ETH Storage Verification display fix
- research-status UI separating production from v3.22 research

The production scanner remains identified as **v3.21.2** because no v3.22 fitted prediction model has been deployed.

## v3.22 Research

Current work evaluates:

- raw market-implied probability
- probability recalibration
- signed strike-distance feature
- walk-forward validation by unseen settlement target
- target-balanced Brier score and log loss
- future calibration analysis

Initial evidence supports continued testing of recalibration but does not support claiming incremental value from signed strike distance.

## Near-Term Roadmap

1. Accumulate additional independent settlement targets.
2. Freeze an expanded dataset.
3. Audit controlled horizon coverage.
4. Rerun unchanged walk-forward validation.
5. Rerun unchanged ablation testing.
6. Review stability and calibration.
7. Freeze a prospective paper-trading rule if supported.
8. Begin controlled paper trading.
9. Continue collecting unseen evidence across multiple days and conditions.

## Later Work

Possible later work includes persistent Live Capture state, more robust archive retry/reconciliation, improved research dashboards, additional features tested only with adequate independent data, and repository/package cleanup for public release.

No roadmap item implies that a real-money automated trading system is currently validated.
