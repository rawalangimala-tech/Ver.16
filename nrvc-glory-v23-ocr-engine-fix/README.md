# NRVC Glory V23 — OCR Engine Fix

Base: NRVC Glory V12 Based V16 / V21-V22 result logic.

Only OCR/result-reading logic is changed:
- Dynamic Tesseract.js loader.
- Worker-based OCR with English model for browser stability.
- Full screenshot plus multiple focused crops and original/contrast/threshold variants.
- PSM 6 and 11.
- COROS, Strava and Garmin result parsing.
- Activity time detects Moving Time / Moving / Active Time / Activity Time / Duration / Elapsed / Waktu Bergerak / Waktu Aktivitas and associates labels on adjacent lines.
- Pace context is explicitly rejected.
- Distance, Pace and HR parsed independently.
- No canvas/layout/branding changes.
