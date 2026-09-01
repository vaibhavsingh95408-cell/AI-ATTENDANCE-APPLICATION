# AI Attendance — Android App

The Jupyter notebook used to design and train the risk-prediction formula is
included at [`ml-notebook/AI_Smart_Attendance_System.ipynb`](ml-notebook/AI_Smart_Attendance_System.ipynb).

This is a daily attendance tracker app with a dark theme, organized into 4 tabs:

**Tab 1 — Mark**
- Add subjects one at a time, or **Add Multiple Subjects at Once** (paste a
  comma- or line-separated list, e.g. a whole semester's subjects in one go)
- **Edit** (pencil icon) a subject to rename it or give it its own
  **custom attendance target** — handy for a lab/practical that needs a
  different % than the rest (e.g. 100% for labs, 75% everywhere else)
- Mark "Present" / "Absent" for each subject every day (tap a button)
- **Bulk Add**: pick a start/end date range and backfill many days at once
  (e.g. your first 100 days) instead of tapping one by one — set lectures/day,
  how many were present, and whether to skip Sundays
- Each subject card shows a live attendance percentage
- Subjects can also be deleted

**Tab 2 — History**
- Day-wise log of every lecture marked, most recent first
- Shows the clock time each lecture was marked (live taps are time-stamped
  automatically; Bulk Add entries show no time since they're historical)

**Tab 3 — Timetable**
- Set how many lectures each subject has on each day of the week (Mon–Sun)
- Used by the Class Planner on the Overview tab to estimate how many weeks
  it will take to hit your target

**Tab 4 — Overview & AI**
- Student profile (set/edit name and roll number from the person icon, top-right)
- **Custom attendance target** (gear icon, top-right): set your own required
  percentage — 60%, 75%, 80%, whatever your college requires — instead of a
  fixed 75%. Every warning, chart, and calculation below uses this target.
- Subject-wise report + warnings for subjects below your target
- Most critical subject, average attendance, and shortage
- **Class Planner**: for each subject, tells you exactly how many more
  classes you need to attend in a row to hit your target (or how many you
  can safely miss), plus a week estimate using your Timetable
- Bar chart (subject-wise attendance, with a reference line at your target)
- Automatic trend detection (comparing recent days vs older days) + line chart
- AI risk prediction (High/Medium/Low) with confidence score and recommendation

Data is saved **permanently on the device** (it persists even after closing and
reopening the app) using SharedPreferences — no account or internet connection
required.

## How to Build (to generate an APK)

1. Install **Android Studio** (free): https://developer.android.com/studio
2. Open Android Studio → **Open** → select this `AttendanceApp` folder.
3. Android Studio will automatically handle the Gradle sync/wrapper (internet
   is required the first time, to download dependencies).
4. Once the sync completes, press the **Run ▶** button at the top — the app
   will launch on an emulator or a connected phone.
5. To get an actual APK: **Build → Build Bundle(s)/APK(s) → Build APK(s)** —
   the APK will be generated at
   `app/build/outputs/apk/debug/app-debug.apk`. This file can be installed
   directly on any Android phone (the phone will need to allow "install from
   unknown sources" in Settings).

## Note on AI Prediction

The original notebook trains a RandomForestClassifier, but the training data
itself is generated using a fixed formula:

```
score = (100 - attendance) * 0.6 + lateRatio * 40 + max(0, -trend) * 1.2
High: score > 55, Medium: score > 25, Low: otherwise
```

Since this formula is deterministic, the app uses the same formula directly
(`AttendanceLogic.predictRisk` in `MainActivity.kt`) — this means the risk
category (High/Medium/Low) will always match what the trained model would
produce. The exact confidence percentage may differ slightly from sklearn's
tree-vote probability (since that comes from the actual trained model), but
the overall behavior is the same.

If you need the exact same confidence number from the real `.pkl` model, the
model would need to be converted to TensorFlow Lite or ONNX and embedded in
the Android app — this is a more advanced setup. Let me know if you'd like to
go that route.
