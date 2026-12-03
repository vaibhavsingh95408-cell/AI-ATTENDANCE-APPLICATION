# AI Smart Attendance (Android)

A Jetpack Compose attendance tracker: mark lectures, edit history, plan how many classes you can skip or must attend,
and see a per-subject risk assessment with a forecast. Everything is stored on the phone in a Room database.
Download link :- https://vaibx.netlify.app/

## Requirements
- **Android Studio Koala (2024.1.1) or newer** (the project uses Android Gradle Plugin 8.5.2, which needs it).
- JDK 17 (bundled with Android Studio), Android SDK 34, device/emulator with Android 7.0 (API 24) or newer.

## Open and run
1. Android Studio -> *Open* -> select this folder. Let Gradle sync (needs internet the first time).
2. Run on a device/emulator.

### Command line / Gradle wrapper
The wrapper *properties* are included (Gradle 8.7), but the binary `gradle-wrapper.jar` and the `gradlew` scripts are not.
Generate them once with any installed Gradle:

    gradle wrapper --gradle-version 8.7

Android Studio does not need them; it downloads Gradle by itself.

### Tests
    ./gradlew test            # planner, risk, forecast and schedule unit tests (app/src/test)

### Release build
1. `keytool -genkey -v -keystore release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias attendance`
2. Copy `keystore.properties.example` to `keystore.properties` and fill it in (both files are git-ignored).
3. `./gradlew assembleRelease` (or `bundleRelease` for Play Store). Release builds use R8 minify + resource shrinking.
   Without `keystore.properties` the release build is produced unsigned.

## How the "AI" works (important)
**The app does not use the model in `ml-notebook/`.** That notebook is an experiment; nothing from it is loaded or run on the phone.

The risk label is a **weighted rule-of-thumb formula**, not a trained model, and it shows no "confidence" percentage:

| Rule | Points |
|---|---|
| Below your target | 5 per percentage point below, max 60 |
| At target, no class can be missed | +20 |
| At target, only 1-2 classes can be missed | +10 |
| Last 14 days are >= 3 points below earlier attendance | 1 per point, max 25 |

Score >= 50 is **High**, >= 20 is **Medium**, otherwise **Low**. Each subject gets its own assessment against its own target
(the default target, or the subject's custom target), and the app lists exactly which rules produced the score.

The **forecast** assumes the attendance rate of the last 14 days continues, and uses the timetable (or the recent lecture count)
for lectures per week.

## Features
- Mark Present/Absent (double-tap protected), undo, edit/delete any past entry, add entries for past dates.
- **Set totals**: type "lectures held" and "lectures attended" for what happened before you used the app, with a live percentage.
  Saving again replaces the numbers (never double counts).
- Per-subject targets, holidays and cancelled classes (skipped by the planner), weekly timetable.
- Overview: risk + reasons, per-subject risk, class planner, forecast, bar chart with target ticks, trend chart, month calendar.
- Daily reminder (also warns when a subject is below or close to its target).
- Backup/restore (JSON), CSV export and PDF report.
- "Load demo data" and "Delete all data" in Settings.
- Data from version 1 (SharedPreferences) is migrated into the database automatically on first launch.

## Project layout
    app/src/main/java/com/attendance/aiapp/
      MainActivity.kt, AttendanceViewModel.kt
      data/      Room entities, DAO, database, settings, demo data, v1 migration
      logic/     pure Kotlin: planner, risk model, forecast, insights (unit tested)
      export/    CSV, JSON backup, PDF
      reminder/  alarm scheduling + notification
      ui/        screens, dialogs, charts, calendar
    app/src/test/  unit tests

## Design notes
- Dark "notebook ink" look: deep navy background, periwinkle accent. Mint / amber / coral are used only to mean safe / at the line / below target.
- Headings and big numbers use the system serif; body text uses the system sans-serif (no font files are bundled).
- Each subject shows a "margin strip" (your attendance vs. your target tick) and a plain verdict such as "3 classes to spare".
- Rare actions (edit, set totals, reset, delete) live in each card's "⋮" menu; subjects are added with the floating button.

## Motion and effects
All effects live in `ui/Motion.kt` and `ui/Premium.kt` and switch off automatically when the phone's animations are turned off
(Settings > Accessibility / Developer options > Animator duration scale = off).
- `LivingBackground`: slow gradient glows + faint particles (one 45 s seamless loop, drawn on a single Canvas).
- `GlassCard`: translucent "frosted" card with a light gradient edge tinted by status colour.
- `tiltOnTouch`: cards lean towards the finger and spring back (touch equivalent of mouse tilt; never blocks taps or scrolling).
- `revealOnScroll`: fade / rise / scale once when an element first scrolls into view, staggered by index.
- `rememberCountUp`: percentages and stat tiles count up on first appearance.
- `pressScale` + `PremiumButton`: springy press, haptic tick, ripple. Success pulse on a subject card after each mark.
- `SkeletonCard`: shimmer placeholder while the database loads. Tabs slide/fade in the direction of travel.
