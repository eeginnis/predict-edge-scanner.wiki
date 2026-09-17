# Installation and Quick Start

> Production: **v3.21.2**  
> Research track: **v3.22**

## Requirements

- Python 3 or another static-file web server
- Modern browser
- Internet access to the configured prediction-market and ETH reference APIs

No machine-learning package is required to run the production browser scanner.

## Start the Scanner

From the scanner directory:

```bash
python3 -m http.server 8787 --bind 0.0.0.0
```

Open:

```text
http://localhost:8787/
```

Use the same browser origin consistently. Browser Local Storage is origin-specific, so `localhost` and a LAN address can have different stored histories.

## Start Live Capture

Select **Start Live Capture** and verify:

- Live Capture reports **LIVE**
- ETH Reference reports **LIVE**
- contract discovery is active
- stored observations are present
- ETH Storage Verification reports **STORED PASS** when valid ETH history exists

### Reload behavior

In the current production build, Live Capture ON/OFF state does not persist across a page reload. After a refresh, verify capture state and restart it if necessary. Refreshing the page does not itself clear stored history.

## Browser Storage

Recent Live History is capped to control browser-storage growth. Independent ETH references are also maintained in dedicated browser storage.

Use **Dataset Backup** before intentional storage maintenance. Do not clear browser site data unless you intend to remove the local dataset.

## External Archive

The scanner can submit newly captured `LIVE_HISTORY` and `ETH_REFERENCE` records to a local append-oriented archive writer. Browser capture is saved first, so archive availability does not block the primary capture path.

The current archive path is fire-and-forget: there is no retry queue for records missed while the writer or storage destination is unavailable.

## Research Workflow

1. Run Live Capture across multiple settlement targets.
2. Export a frozen dataset.
3. Record its checksum and counts.
4. Audit controlled T−30/T−15/T−10/T−5 coverage.
5. Train only on earlier targets.
6. Evaluate later unseen targets.
7. Paper trade before considering any live deployment.
