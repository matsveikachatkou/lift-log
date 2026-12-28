# lift-log

Phone-friendly strength log: a three-day full body plan, plate loading, rest timer, cardio, and an estimated one-rep max chart. One HTML file, no build step.

## How it runs

The same `index.html` works in two places:

- **GitHub Pages (or any HTTPS static host):** no account. Sessions are stored in the browser's `localStorage` on that device. A service worker makes it open offline.
- **As a claude.ai artifact:** sessions are saved in the artifact's database, through `claude.use("db")`. Pushing here does not update that copy.

There is no sync between devices on GitHub Pages. Use Backup in the app to export the log and import it elsewhere. Importing only adds sessions that are missing, so it is safe to repeat.

Training data is not in this repo. Do not commit backup files (`lift-log-*.json` is ignored).

### Publish on GitHub Pages

Push to GitHub, then Settings > Pages > Deploy from a branch > `main`, `/ (root)`.

On iPhone, add the page to the Home Screen before logging and always open it from there: the Home Screen app and Safari keep separate storage, and Safari can clear a site's data after a week without use.

### Run locally

`python3 -m http.server`, then open http://localhost:8000

## Where things are in `index.html`

- `L`: exercises, with starting weight, step and rest time
- `KIND`: types of exercise you can add in the app (step, rest, plates or not)
- `NOTES`: the "How it felt" options
- `P`: the plan for days A, B and C
- `suggest()`: picks the next weight
- `FORM`: the form animations behind "Show form". Each lift has its steps and `at(d)`, the joint positions at depth `d`. An exercise without an entry shows no button

## Progression rules

- All reps done and marked "2+ reps left": add one step (2.5 kg on the main lifts)
- All reps done but a grind, or effort not marked: repeat the weight once. All reps again at the same weight: add one step
- Missed reps: repeat the weight
- Missed reps twice in a row at the same weight: drop 10%
- Sets at different weights: the weight most sets used counts (the heavier one on a tie). Any set below it means repeat that weight
- Light squat on day C: about 85% of the last heavy squat
- Barbell and Smith suggestions round down to what plates can make: the bar plus steps of 2.5 kg. Smith machine bench counts a 13.6 kg bar unless another is picked, so its weights go 53.6, 56.1, 58.6
- Plank follows the same rules, 5 seconds at a time up to 60

If all reps are done and effort isn't marked, saving asks once. A second tap saves without it.

Estimated one-rep max uses Epley: `weight * (1 + reps / 30)`.

## Session format

`sessions/<id>`:

```json
{"date": "2026-01-05", "at": 1767600000000, "type": "lift", "day": "A", "note": "",
 "items": [{"k": "squat", "w": 70, "n": 3, "t": 6, "light": false, "feel": "easy", "sets": [6, 6, 6]}]}
```

`n` is planned sets, `t` is target reps. When sets differ in weight, the item also has `ws`, one weight per set (`"w": 70, "ws": [70, 70, 67.5]`), and `w` is the weight most sets used. Without `ws`, every set was at `w`.

Exercises you add in the app have a key that starts with `x-` and carry their definition in each item: `"k": "x-leg-press", "x": {"n": "Leg press", "c": "machine", "w": 80, "s": 3, "r": 8}` (name, kind, start weight, sets, reps or seconds). The list is also kept under `lift-own` in `localStorage`, and as `own` in backups.

The key `bench` is the Smith machine bench. The free barbell version is `barbench`.
Cardio sessions have `type: "cardio"` and a `cardio` list of `{type, min, pulse}`.

"Copy all as CSV" in the app gives one row per set, ready for pandas.
