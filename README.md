<p align="center">
  <img src="assets/icon.png" width="120" alt="Habit Buddy app icon">
</p>

<h1 align="center">Habit Buddy</h1>

<p align="center">
  <b>A gamified habit tracker for iPhone with interactive widgets and forgiving streaks.</b><br>
  Swift · SwiftUI · SwiftData · WidgetKit · App Intents · Swift Charts
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swift-6.2-F05138?logo=swift&logoColor=white" alt="Swift 6.2">
  <img src="https://img.shields.io/badge/Platform-iOS-000000?logo=apple&logoColor=white" alt="iOS">
  <img src="https://img.shields.io/badge/Tests-29-2EA44F" alt="29 tests">
  <img src="https://img.shields.io/badge/Status-personal%20project-F2C94C" alt="Personal project">
</p>

> **About this page.** I built Habit Buddy for my own daily life. I am considering releasing it publicly, so the source code stays private for now. This page shows what the app does and how it is built.

<p align="center">
  <img src="screenshots/today.png" width="200" alt="Today view with streak band">
  <img src="screenshots/calendar.png" width="200" alt="Calendar with colour levels">
  <img src="screenshots/stats.png" width="200" alt="Statistics">
  <img src="screenshots/achievements.png" width="200" alt="XP, levels and badges">
</p>
<!-- To add later: screenshots/widgets.png (width 420) and screenshots/demo.gif (width 200) -->

## Why I built it

Day 23 of a new habit. One busy day, one missed check mark, and the streak drops back to zero. That was usually the moment I gave up.

Most habit trackers punish you for being human. I wanted one that motivates instead: a joker for a bad day, a mini version of a habit for low-energy days, and a little celebration when things go well. I could not find it, so I built it for myself.

## What it does

Habit Buddy helps people build habits without the guilt that most streak apps create. Missing one day should not erase three weeks of progress.

- **Today view, calendar with colour levels, statistics** (week to year, swipeable) and a **year overview**
- **Three goal types:** check off, amount (e.g. 8 glasses of water) and duration (e.g. 20 minutes of reading), with flexible schedules
- **Gamification:** XP, levels, 12 badges and confetti
- **Forgiving streaks:** jokers, pausing, skipping and logging past days
- **Mini goals:** a small fallback version of a habit keeps the streak alive on hard days
- **Perfect-day streak** for days where everything is done, shown as a connected green band in the today view and calendar
- **Focus mode** with a timer for duration habits
- **Smart reminders** only on days that are still open, with a suggested time based on when you actually complete the habit
- **Widgets** (small, medium, large and lock screen) with buttons to tick off habits right from the home screen
- **Private:** everything stays on the device. No account, no server, no AI.

## Engineering highlights

### Interactive widgets with a shared database

```mermaid
flowchart LR
    subgraph App Group container
        DB[(SwiftData store)]
    end
    APP[Habit Buddy app] <--> DB
    W[Widget extension<br>WidgetKit] -->|reads snapshot| DB
    I[ToggleHabitIntent<br>App Intents] -->|writes completion| DB
    W -. button tap .-> I
    I -->|change token| APP
```

- The app and the widget extension run in **separate processes** and open the **same SwiftData store** in a shared App Group container.
- Tapping a widget button runs an **App Intent inside the widget process**, which writes the completion directly to the database. A change token tells the app to refresh when it comes back to the foreground.
- **Safe migration:** when the widget was introduced, existing data was copied from the old location into the shared container once, and the original files stay in place as a backup. If the App Group is missing, the app falls back to the old store instead of showing no data.

### A pure streak engine

- Streaks are **calculated from the raw completion history, never stored**. Editing a past day simply produces a new, correct result.
- **Joker rule:** every 7 completed days (or 4 completed weeks in a row) earn a joker, up to 2 at a time. A missed day uses a joker automatically, so the streak survives but does not grow.
- Skipped and paused days are neutral: they neither extend nor break a streak.

### Other details

- The focus timer derives elapsed time from dates instead of a ticking counter, so it stays correct while the app is in the background.
- Shared core logic (streaks, schedules, analytics, progression, reminder planning) lives in a module used by both app and widget, and compiles as a Swift package, so the tests run with `swift test` on the Mac without a simulator.

### Testing

**29 tests** with Swift Testing cover streaks, jokers, calendar ranges, reminders and copying the database during migration.

## Tech stack

| Area | Technology |
|---|---|
| Language | Swift 6.2 |
| UI | SwiftUI |
| Persistence | SwiftData in an App Group container |
| Widgets | WidgetKit (home screen and lock screen), App Intents |
| Charts | Swift Charts |
| Platform APIs | UserNotifications |
| Testing | Swift Testing, Swift Package Manager |

## Numbers

| | |
|---|---|
| Swift code | ~7,100 lines in 50 files |
| Automated tests | 29 |
| Targets | iOS app and widget extension |
| Language of the app | German |

## Status

Built for my own use and still growing. A public release is something I am considering.

## Contact

Built by **Ebenezer** ([@daebi-dev](https://github.com/daebi-dev)). Questions, ideas or feedback? I would love to hear from you, reach out via my GitHub profile.

<sub>© Ebenezer. All rights reserved. This repository contains no source code of the app.</sub>
