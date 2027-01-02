# lift-log

Phone-friendly strength log: a three-day full body plan, plate loading, rest timer, cardio, and an estimated one-rep max chart. One HTML file, no build step.

## How it runs

The same `index.html` works in two places:

- **GitHub Pages (or any HTTPS static host):** no account. Sessions are stored in the browser's `localStorage` on that device. A service worker makes it open offline.
- **As a claude.ai artifact:** sessions are saved in the artifact's database, through `claude.use("db")`. Pushing here does not update that copy.

Sign in under History > Cloud to sync the log between devices (see below). Without that, use Backup in the app to export the log and import it elsewhere. Importing only adds sessions that are missing, so it is safe to repeat.

Training data is not in this repo. Do not commit backup files (`lift-log-*.json` is ignored).

### Publish on GitHub Pages

Push to GitHub, then Settings > Pages > Deploy from a branch > `main`, `/ (root)`.

On iPhone, add the page to the Home Screen before logging and always open it from there: the Home Screen app and Safari keep separate storage, and Safari can clear a site's data after a week without use.

### Cloud sync

The GitHub Pages copy can keep the log in Firebase: Firestore for the data, email and password for sign-in. `CLOUD` in `index.html` talks to it over REST, so there is no SDK to load.

- **Setup:** put `apiKey` and `projectId` from the Firebase web config in `FIREBASE`. They are not secrets. Leave them empty to turn the feature off. Publish `firestore.rules`, which lets each account reach only its own `users/<uid>/sessions`. Create accounts in the Firebase console, since the app has no sign-up.
- **Phone first:** saving never waits for the network. The app syncs when it opens, comes back to the front, goes online, or after each change. iPhone does not let a web app sync while it is closed.
- **Conflicts:** the later change wins, but an edit beats a deletion.
- **Deletions:** these leave a `deleted` marker in the cloud. A session that is just missing on one side is copied back, so an emptied phone or database can't wipe the other.
- **State:** `lift-sync` in `localStorage` holds the sign-in and what was last synced. `lift-sessions` keeps its format. Cloud copies also have `saved`, the time of the change.

### Run locally

`python3 -m http.server`, then open http://localhost:8000

## Where things are in `index.html`

- `L`: exercises, with starting weight, step and rest time
- `KIND`: types of exercise you can add in the app (step, rest, plates or not)
- `NOTES`: the "How it felt" options
- `P`: the plan for days A, B and C. `PLAN` adds what a cardio day starts with
- `MINE`, `move()`, `cutEx()`: your changes to that plan. `grab()` and what follows it: hold and drag
- `CARDIO`, `DET`: the cardio activities, and the optional details (incline, speed, level) each can have
- `ALT`, `LIKE`: lifts offered as swaps, and which lifts can stand in for each other
- `last()`, `lastTime()`: the "Last time" lines above the sets
- `weigh()`: the Body tab
- `suggest()`: picks the next weight
- `warmups()`: the lighter sets shown before the first heavy one. Ticks stay in the draft and are never logged
- `bests()`, `beaten()`: personal records, worked out from the log each time, so nothing extra is stored
- `recap()`: the summary after saving, see below
- `done()`, `change()`, `undo()`, `R()`: marking a set, changing it, taking it back, and the reps its button will log
- `ring()`: what happens when rest ends
- `upNext()`, `dock()`: the bar at the bottom, either one button for the next set or exercise, or the rest timer
- `view()`: the four tabs, Workout, Progress, Body and History. A wide screen shows the workout next to one of the others
- `side()`, `calendar()`, `sess()`: This week, the month calendar, and the sessions of the day you tap
- `trend()`, `chart()`: the strength tiles under Progress
- `--head`, `--panel`, `--ac` and the other colours at the top of the CSS: yellow areas in light mode, dark with yellow accents in dark mode
- `textSize()`: follows the iPhone's text size setting. Give text sizes in `rem`, so they grow with it
- `FORM`: the form animations behind "Show form". Each lift has its steps and `at(d)`, the joint positions at depth `d`. An exercise without an entry shows no button. Cardio activities also show it as a still picture, in the barbell's place

## Progression rules

- All reps done and marked "2+ reps left": add one step (2.5 kg on the main lifts)
- All reps done but a grind, or effort not marked: repeat the weight once. All reps again at the same weight: add one step
- Missed reps: repeat the weight
- Missed reps twice in a row at the same weight: drop 10%
- Sets at different weights: the weight most sets used counts (the heavier one on a tie). Any set below it means repeat that weight
- First time, or never logged with a weight: the start weight. A session saved without a weight is passed over
- Light squat on day C: about 85% of the last heavy squat
- Barbell and Smith suggestions round down to what plates can make: the bar plus steps of 2.5 kg. Smith machine bench counts a 13.6 kg bar unless another is picked, so its weights go 53.6, 56.1, 58.6
- Plank follows the same rules, 5 seconds at a time up to 60

If all reps are done and effort isn't marked, saving asks once. A second tap saves without it.

Estimated one-rep max uses Epley: `weight * (1 + reps / 30)`.

## Logging a set

- A tap on a set only opens it. Nothing is logged and no timer starts.
- The button at the bottom logs the next set, or the open one if it is still to do. The - and + next to it change the reps first.
- The set just logged stays open while you rest, to correct it. When rest ends the next set takes over. While a done set is open and no rest is running, the button only goes back to the next set, so it can't log one by mistake.
- "Mark not done" keeps the reps you picked. "Delete set" can be put back until the next tap.
- More reps than the target carry over to the next sets at the same weight. Fewer don't.
- Reps picked for a set still to do are in the draft only, as `rep`. The saved format has no trace of them.
- Editing an old session starts no rest timer.

## Swaps

"Swap for today" puts another lift in a planned one's place until the session is saved, with the same sets and usually the same reps. It is offered until the first set is done. The plan never changes, and a swap with nothing done goes back the next day. A swap the app does not have built in is saved as an own exercise (`x-` key), so older copies of the app can read it.

## Moving and removing exercises

Hold an exercise for half a second and drag it up or down. The small x removes it. Both are in the workout list itself, also for cardio. With a keyboard, Alt and an arrow key move it. The order is kept for that day of the plan. Removing asks whether it is just for today or for every day A (or B, C, cardio), and "Put back" undoes either. One removed just for today returns with the next session, or the next day if nothing was done. Saved sessions never change. While an old session is edited, moving and removing only touch that session.

The changes are in `lift-plan` in `localStorage`, as `{"A": {"order": ["bench", "squat", "row", "plank"], "off": ["plank"]}}`, and as `plan` in backups. Importing a backup uses its plan only on a device where the plan was never changed. Cloud sync does not include it.

## Cardio

A cardio day works like a lifting day: open any activity in any order, mark it done, swap it for today, add or remove one. Inside the app an activity is an exercise with the key `c:` plus its name and a single "set", its minutes. The bar at the bottom marks it done, without a rest timer.

One tap is enough: minutes come from last time. Details are optional and folded away. Machine settings (incline, speed, level, rpm, strokes, temperature) carry over from last time and are saved with the session. Pulse and swim lengths are results, so they start empty each time.

## Summary after saving

Saving a new session shows what you did and how each exercise compares with the last time you did it. New records show there too, with fireworks. Edits don't show it.

- Total lifted is weight times reps, counting both hands for dumbbells. Planks and carries have no reps, so they are left out.
- Time runs from the first to the last set ticked. It is only shown if the sets were ticked during the workout (10 minutes to 3 hours, same date), and is never logged. Cardio uses its minutes.
- Light days compare with light days. Without a last time or a weight, it says so instead.

## Body weight

Optional, one entry a day, in the Body tab. It shows each barbell lift's best estimated max divided by the latest body weight. The workout page has a small link when there is no entry from the last seven days.

## Rest alert

When rest ends, the screen flashes and the phone vibrates. No iPhone browser lets a web page vibrate the phone, so there it only flashes. There is no sound, by choice.

A web app can't alert while the phone is locked or another app is open, so the screen stays on while the timer runs (iOS 18.4 or later for the Home Screen app).

## Personal records

A record is a heavier set than ever before or a higher estimated one-rep max. Without a weight, it is the most reps or seconds in a set. The Progress tab shows each best set on a weight plate, yellow for a week after it beat an earlier day. Light days don't count, the first time you do a lift doesn't celebrate, and neither does editing an old session.

## Session format

`sessions/<id>`:

```json
{"date": "2026-01-05", "at": 1767600000000, "type": "lift", "day": "A", "note": "",
 "items": [{"k": "squat", "w": 70, "n": 3, "t": 6, "light": false, "feel": "easy", "sets": [6, 6, 6]}]}
```

`n` is planned sets, `t` is target reps. When sets differ in weight, the item also has `ws`, one weight per set (`"w": 70, "ws": [70, 70, 67.5]`), and `w` is the weight most sets used. Without `ws`, every set was at `w`.

Exercises you add in the app have a key that starts with `x-` and carry their definition in each item: `"k": "x-leg-press", "x": {"n": "Leg press", "c": "machine", "w": 80, "s": 3, "r": 8}` (name, kind, start weight, sets, reps or seconds). The list is also kept under `lift-own` in `localStorage`, and as `own` in backups.

The key `bench` is the Smith machine bench. The free barbell version is `barbench`.
Cardio sessions have `type: "cardio"` and a `cardio` list of `{type, min, pulse}`. Each can also have the numbers `incline` (%), `speed` (km/h), `level`, `rpm`, `strokes` (per minute), `lengths` and `temp` (°C), only when known. Copies of the app from before these existed skip them, also when they import a backup.

Body weight is stored next to the sessions as `sessions/w<date>`: `{"date": "2026-01-05", "at": 1767600000000, "note": "", "type": "weight", "kg": 78.4}`. That way backups, cloud sync and the Firestore rules cover it. Older copies of the app skip it.

"Copy all as CSV" in the app gives one row per set and one per weigh-in (type `weight`), ready for pandas. Cardio details are text in the last column.
