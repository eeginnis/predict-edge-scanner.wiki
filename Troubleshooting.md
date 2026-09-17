# Troubleshooting

## Live Capture Is OFF After Reload

Current v3.21.2 behavior does not persist the Live Capture ON/OFF state across page reloads.

**Action:** select **Start Live Capture** again and confirm the status changes to LIVE.

A reload does not itself clear stored history.

## Stored Observations Stay at 2000

This is expected. Browser Live History is capped at approximately 2,000 observations. New captures can replace older rows in the rolling browser view.

Use the external archive and frozen exports for longer-term research preservation.

## ETH Storage Verification Says No Reference Found

The current production source includes a display fix that reads the dedicated ETH reference history directly. If the message reappears:

1. verify the ETH Reference is LIVE;
2. verify dedicated ETH history exists;
3. confirm the browser is using the expected origin;
4. do not clear Local Storage as a first troubleshooting step.

## History Appears Missing on Another URL

Browser Local Storage is origin-specific. `localhost`, a LAN IP, and another hostname can each have separate storage.

Use the same origin that originally captured the dataset.

## Archive Writer Is Unavailable

The browser capture path is intentionally saved before archive dispatch. An archive outage should not stop primary browser capture.

However, the current fire-and-forget implementation has no retry queue, so records generated during the outage may not be present in the external archive.

## Market Percentage vs Model Confidence

The scanner's market percentage is market-implied probability. Do not interpret it as a separately trained model confidence unless the UI explicitly identifies a validated research/model output.

## Dataset Counts Look Large

Check **independent settlement targets**, not just row counts or contract counts. Multiple strike contracts can share one settlement event.

## Before Changing Production

- create a rollback backup;
- inspect the exact source section;
- make the smallest possible change;
- verify core capture/storage functions remain present;
- browser-test the change without clearing history.
