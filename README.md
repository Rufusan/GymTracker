# GymTracker

GymTracker is a simple workout log that runs in the browser and can be installed on a phone as an app (PWA). It is built for quick use at the gym: add a training, fill in the exercises, series and loads, and see how you progress compared to previous sessions.

All data is stored locally on the device (`localStorage`), the app works offline and does not need an account or a server. The interface is available in Polish and English.

## Main features

**Trainings**
- List of trainings with sorting, filtering (name, date range), multi-select, edit and delete
- Automatic training name in the format `<Week>T:<Number>-<Year>` (e.g. `12T:II-2026`), continuing the numbering from the last training
- Body weight saved with every training
- Total lifted weight of every training visible directly in the list (sortable column)

**Exercises**
- Exercise table inside every training: type, exercise, load and up to 6 series of repetitions, edited inline
- Built-in exercise catalogue grouped by muscle group, plus your own custom exercises
- Exercise rating (1-5 stars) and average rating per training
- Reordering of exercises, filtering and sorting
- Colouring depending on the total number of repetitions
- Comparison with the previous session of the same exercise (▲/▼ for load and total repetitions)

**Training summary**
- Total number of exercises, average rating, body weight
- Total lifted weight (repetitions x load, summed over all non-cardio exercises)

**Data**
- PDF export of selected trainings
- JSON export and import (merge or replace)

**Settings and PWA**
- Light and dark theme, Polish and English language, screen orientation lock
- Installable and usable offline (service worker)

## Running locally

The app is a static site (HTML, CSS and vanilla JavaScript, no build step). Serve the repository folder with any static web server, for example:

```
python3 -m http.server 8000
```

and open `http://localhost:8000`. A service worker requires `http://localhost` or `https`, so opening `index.html` directly from disk will not enable offline mode.

## Changelog

Detailed list of changes between versions is in [CHANGELOG.md](CHANGELOG.md).
