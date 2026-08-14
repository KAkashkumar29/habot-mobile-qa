# Performance Profiling Plan

## Key journeys
- App launch
- Find LSA
- LSA details
- Booking confirmation

## Metrics
- Cold start time
- Warm start time
- Screen transition latency
- API response latency
- Frame drops / jank
- Memory usage
- CPU usage
- Network payload size

## Method
1. Run each journey on a consistent device/emulator.
2. Capture baseline measurements.
3. Repeat at least 3 times.
4. Record median and notable outliers.
5. Compare against the agreed performance budget.
6. Attach raw logs/screenshots to the submission.

> No performance numbers are claimed in this repository until measurements are actually collected.
