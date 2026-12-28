# lift-log

Phone-friendly strength log: a three-day full body plan, plate loading, rest timer, cardio, and an estimated one-rep max chart. One HTML file, no build step.

Live version: https://claude.ai/artifact/7bLVEciFqUUP2a5fnz75eM (private)

## How it runs

Sessions are saved in the database of the claude.ai artifact, through `claude.use("db")`. Opened as a local file, `index.html` works for layout and logic, but shows "Not connected" and cannot save sessions. Training data is not in this repo.

Changing this file does not update the live version. It has to be published to the artifact again.

## Where things are in `index.html`

- `L`: exercises, with starting weight, step and rest time
- `P`: the plan for days A, B and C
- `suggest()`: picks the next weight

## Progression rules

- All reps done and marked "2+ reps left": add one step (2.5 kg on the main lifts)
- Hard, unmarked or missed reps: repeat the weight
- Missed twice in a row at the same weight: drop 10%
- Light squat on day C: about 85% of the last heavy squat

Estimated one-rep max uses Epley: `weight * (1 + reps / 30)`.

## Session format

`sessions/<id>`:

```json
{"date": "2026-01-05", "at": 1767600000000, "type": "lift", "day": "A", "note": "",
 "items": [{"k": "squat", "w": 70, "n": 3, "t": 6, "light": false, "feel": "easy", "sets": [6, 6, 6]}]}
```

`n` is planned sets, `t` is target reps. Cardio sessions have `type: "cardio"` and a `cardio` list of `{type, min, pulse}`.

"Copy all as CSV" in the app gives one row per set, ready for pandas.
