# GymTracker
Gym Tracker Application

Changelog:
Version 1.0.0:
Initial development with basic functionality.

Version 1.1.0:
 - Added exercise rating
 - PDF upload
 - Import/upload to JSON
 - Filtering
 - Language EN/PL

Version 1.2.0:
 - Added settings to change language and theme (light/dark)

Version 1.3.0:
 - Added body weight to training
 - Split biceps and triceps to separate groups
 - Reordering exercises
 - Confirmation popup when deleting exercise

Version 1.4.0:
 - Colouring exercises depending on number of repetitions

Version 1.5.0:
 - Add settings for adding new exercies

Version 1.5.1:
 - Internal code cleanup and refactoring

Version 1.6.0:
 - Comparison with the previous session of the same exercise (▲/▼ arrows for load and total reps)
 - Total number of exercises shown in training details

Version 1.7.0:
 - Automatic training name when adding a new training, format <WeekNumber>T:<TrainingNumber>-<Year> (e.g. 12T:II-2026)
 - Training number uses Roman numerals; week number increases with the first training of a new week (week starts on Monday)
 - Name is recalculated when the training date is changed (until the name is edited manually)
 - Fixed "today"/"yesterday" date helpers using UTC instead of local date
 - Service worker cache bumped to v6
