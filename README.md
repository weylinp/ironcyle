# IronCycle — build 2026.11.29-7

Responsive workout tracker for the IronCycle 5-week strength program.

## Run locally
1. Extract this folder.
2. Open a terminal in the folder.
3. Run `python3 -m http.server 8000`.
4. Visit http://localhost:8000.

## Included
- Six configured exercises, five weeks, three days per week, 8–12 reps.
- Warmup 1 at 25%, Warmup 2 at 50%, and two working sets.
- Check-off tracking that saves prescribed weight, reps, actual loaded weight, and completion status for each set.
- Automatic rest timer after checking off a set: 30 seconds after warmups and 90 seconds after working sets, with pause, resume, restart, and skip controls.
- Expandable workout history with exercise-by-exercise set details.
- Plate calculator with illustrated barbell and miniature plate-loading graphics on every exercise card and set.
- Plate selection optimized for closest achievable weight, then fewest plates per side.
- Editable working weights and plate inventory.
- Local browser storage; data does not sync between devices.