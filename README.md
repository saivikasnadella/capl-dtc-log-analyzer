# DTC and Error Frame Log Analyzer (CAPL)

A CAPL script for Vector CANoe that monitors CAN bus traffic for UDS DTC reports and bus-level error frames, logging results to CSV for offline review.

## What it does

- Watches for CAN error frames and logs each occurrence with a timestamp
- Watches for UDS DTC report responses (SID 0x59, response to ReadDTCInformation) within the standard UDS physical response range (0x7E8–0x7EF)
- For each DTC found, resolves the reporting ECU (by response ID) and a human-readable description (via lookup table)
- Writes all findings to `dtc_error_log.csv`

## DBC-independent by design

This script does not reference any DBC-defined signal or message name. It works entirely from raw CAN IDs and byte-level UDS parsing, using a wildcard message handler (`on message *`) and the standard UDS response addressing convention. That means it can be dropped into any CANoe workspace, with any DBC loaded (or none at all), and run without modification.

The one place it makes an assumption is the UDS response ID range (`gUdsRespIdMin` / `gUdsRespIdMax`, defaulted to the standard 0x7E8–0x7EF). If a project uses non-standard or extended addressing, that's the single point to adjust.

The tradeoff: since it doesn't rely on a DBC, ECU names are generic labels derived from the response ID (e.g., `ECU_0x7E8`) rather than real node names. The `getEcuName()` function is the extension point if you want to layer in real names from a project-specific DBC.

## Run it

1. Open in Vector CANoe as a CAPL node in any simulation setup
2. Start the measurement
3. Press `s` to inject simulated DTC traffic from 3 example ECUs (for demo purposes, since this is meant to run standalone without a real log file)
4. Check the Write window for live output, and `dtc_error_log.csv` for the full logged results

## Notes

- DTC codes and descriptions in the lookup table are fabricated for demonstration, not tied to any real vehicle or program
- Error frame detection is structurally correct and will fire on real bus errors or errors present in a replayed log file; it cannot be synthetically triggered from within CAPL alone
- File I/O function names (`openFileWrite`, `writeFileLine`, `closeFile`) may vary slightly across CANoe versions — verify against your installed version if you hit a compile error there

## Background

I work as a Vehicle Integration Engineer on autonomous Class 8 trucks, using CAPL daily for CAN/J1939 diagnostics and fault analysis. This script demonstrates that workflow — DTC extraction, ECU attribution, and error frame logging — in a clean, DBC-independent, shareable form.