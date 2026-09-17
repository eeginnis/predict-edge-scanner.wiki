# Predict Edge Scanner

**Project Wiki:** https://github.com/eeginnis/predict-edge-scanner/wiki

Predict Edge Scanner is a research-oriented cryptocurrency prediction-market scanner designed to collect, analyze, and validate short-horizon contract data against an independent ETH price reference.

> **Current status**
> - Production scanner: **v3.21.2**
> - Model research: **v3.22**
> - Live data collection: Supported
> - Independent ETH reference capture: Supported
> - Controlled backtesting: Supported
> - External research archive: Supported
> - v3.22 fitted prediction model: **Not deployed**
> - Real-money automated trading: **Not supported**

## Project Overview

The scanner preserves prediction-market pricing, contract metadata, settlement timing, lifecycle state, and independent ETH references so later research can reconstruct what was actually observable before settlement.

Current controlled research uses T−30, T−15, T−10, and T−5 minute horizons. Validation is grouped by settlement target so multiple strikes sharing the same settlement event do not masquerade as independent predictions.

## Production and Research

### v3.21.2 — Production pipeline

The current production scanner provides live contract discovery, independent ETH capture, lifecycle tracking, browser history, data eligibility diagnostics, controlled dataset construction, export, and supplemental external archival.

### v3.22 — Research track

The initial v3.22 study compares raw market-implied probability, probability recalibration, and recalibration plus signed strike distance. On the first controlled frozen dataset, recalibration warranted further testing while signed strike distance did not demonstrate incremental predictive value beyond recalibration.

That result is preliminary. The original controlled experiment contained only seven independent settlement targets from one day. No fitted v3.22 model is deployed.

## Validation Philosophy

Multiple contracts can share one settlement target. Those contracts are useful contract-level examples, but they are not independent predictive events.

Predict Edge therefore uses chronological validation:

```text
Earlier settlement targets -> TRAIN -> later unseen settlement targets
```

Primary metrics are Brier score and log loss. Accuracy is secondary. Calibration is evaluated when the number of independent targets is sufficient.

## Research Pipeline

```text
Prediction Market API + Independent ETH Reference
                    |
                    v
            Predict Edge Scanner
                    |
          +---------+---------+
          |                   |
          v                   v
   Browser Storage      External Archive
          |                   |
          +---------+---------+
                    |
                    v
             Frozen Dataset
                    |
                    v
      Walk-Forward + Ablation Tests
                    |
                    v
             Paper Trading
```

## Research Safety

Predict Edge deliberately separates data collection, research, validation, paper trading, and any possible future deployment. A high displayed market probability is not automatically a validated model confidence or trade signal.

High-confidence action logic remains disabled while out-of-sample evidence is still being accumulated.
