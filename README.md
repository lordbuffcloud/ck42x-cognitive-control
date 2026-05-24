# CK42X Cognitive Control Training Lab

A public, static, local-first cognitive control trainer for metacognition, attention regulation, CBT thought audits, ACT defusion, identity conditioning, daily metrics, and weekly calibration.

Live app: https://lordbuffcloud.github.io/ck42x-cognitive-control/

## Features

- Learn plain-English mechanisms behind cognitive control.
- Run active recall and scenario drills.
- Build guided training reps from trigger → label → control move → evidence.
- Track daily checks, cognitive metrics, 14-day score trend, journal entries, and weekly reviews.
- Use the Daily Worksheet for a fast observe → name → act → evidence loop.
- Export JSON, import JSON, and reset local data from the browser.

## Privacy model

This is a static browser app. There is no backend, no account system, no analytics, and no server-side sync.

Saved data uses `localStorage` in the user's browser:

- `ck42x.cognitiveControl.v1` — main trainer state, metrics, journal, reps, quiz/scenario scores, and weekly reviews.
- `ck42x.cognitiveControl.worksheet.v1` — Daily Worksheet history.

Clearing browser storage deletes saved data. Use **Export JSON** before clearing data or switching devices, then **Import JSON** on the target browser.

## Run locally

Serve the folder with any static server:

```bash
python3 -m http.server 4173
```

Then open <http://127.0.0.1:4173/>.

## Deployment

The app is deployed as static files on GitHub Pages from the `main` branch root.

## License

MIT
