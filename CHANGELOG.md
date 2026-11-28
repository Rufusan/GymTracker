# Changelog

All notable changes to GymTracker. Newest version first.

## Version 1.9.0

- Trainings list on the main page has a new sortable column "Podniesiona waga" / "Lifted weight" with the total lifted weight of every training (shown as "-" when there is no loaded exercise)
- Total lifted weight is formatted the same way in the list and in the training header
- Removed unused files: `index_.html` (old backup of the main page), `settings-panel.html` (not referenced anywhere), `styles-additions.css` and `styles-settings-exercises.css` (not linked in any page, their rules already exist in `styles.css`)
- Service worker cache bumped to v11

## Version 1.8.2

- Unified naming: "Masa" renamed to "Waga" everywhere in the Polish UI (trainings list column, training form label, total lifted weight label in the training header, PDF export)
- Split documentation: README.md now only describes the app and its main features, detailed changes live in CHANGELOG.md
- Service worker cache bumped to v10

## Version 1.8.1

- Training header: label "Masa ciała" renamed to "Waga ciała" (PL)
- Service worker cache bumped to v9

## Version 1.8.0

- Training header shows the total lifted weight: for every exercise (total reps of all series x load), summed over the whole training
- Cardio exercises are not included; the value is recalculated live when reps, load or exercise type change
- Service worker cache bumped to v8

## Version 1.7.1

- Week number in the training name is now a continuous counter of training weeks (it no longer depends on the calendar week and is not reset at the start of a new year)
- First training with no numbered training before it starts at 1T:I
- Service worker cache bumped to v7

## Version 1.7.0

- Automatic training name when adding a new training, format <WeekNumber>T:<TrainingNumber>-<Year> (e.g. 12T:II-2026)
- Training number uses Roman numerals; week number increases with the first training of a new week (week starts on Monday)
- Name is recalculated when the training date is changed (until the name is edited manually)
- Fixed "today"/"yesterday" date helpers using UTC instead of local date
- Service worker cache bumped to v6

## Version 1.6.0

- Comparison with the previous session of the same exercise (▲/▼ arrows for load and total reps)
- Total number of exercises shown in training details

## Version 1.5.1

- Internal code cleanup and refactoring

## Version 1.5.0

- Add settings for adding new exercises

## Version 1.4.0

- Colouring exercises depending on number of repetitions

## Version 1.3.0

- Added body weight to training
- Split biceps and triceps to separate groups
- Reordering exercises
- Confirmation popup when deleting exercise

## Version 1.2.0

- Added settings to change language and theme (light/dark)

## Version 1.1.0

- Added exercise rating
- PDF upload
- Import/upload to JSON
- Filtering
- Language EN/PL

## Version 1.0.0

- Initial development with basic functionality.
