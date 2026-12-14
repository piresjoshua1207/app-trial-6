# StudySprint — Smart Study Planner & Active-Recall Tracker

**Competition Track:** IAIB 2026 — BUILD (Education)  
**Live Demo:** `[Insert Your GitHub Pages Link Here]`  
**Repository:** `https://github.com/piresjoshua1207/app-trial-2`

---

## Overview

**StudySprint** is a responsive, browser-based personal study planner, revision tracker, and active-recall tool designed to help students stay consistent before exams. Built with pure HTML, CSS, JavaScript, and Chart.js, it requires **zero login or sign-up** and stores all study logs, exam schedules, flashcards, and streak milestones locally in the browser using `localStorage`.

---

## Core Features Implemented (F1–F6)

### F1. Quick-Log Study Session & Strict Input Validation
* Log sessions using one-tap subject pills (`Maths`, `Science`, `English`, `History`, `Geography`), quick duration chips (`15m–90m`) or custom minutes (`1–600`), a `1–5` confidence rating, and a built-in **Focus Timer**.
* Enforces strict validation: rejects empty topics, invalid subjects, out-of-range minutes, future dates, and unrealistic years (restricted to `2020–2100`).

### F2. Persistent Study History (`localStorage`)
* Displays all logged sessions in reverse chronological order (newest first) and persists automatically across page reloads.
* Includes preloaded fictional sample data and a one-click **Reset Sample Data** button for instant testing.

### F3. Edit & Delete Entries
* Edit any previously saved study session or delete entries cleanly, immediately recalculating dashboard KPIs, charts, subject readiness percentages, streaks, and smart alerts.

### F4. Multi-Criteria Search & Filtering
* Filter saved study history in real time by **keyword search** (topic or subject), **subject dropdown**, and **date range (`From Date` to `To Date`)** with validation preventing `From Date > To Date`.

### F5. 7-Day Study Dashboard & Goal Tracking
* Tracks total hours studied in the last 7 days, total sessions logged, and the **weakest subject** based on lowest average confidence.
* Features an editable weekly study-hours target with a live progress meter and a **Chart.js** subject-wise bar chart.

### F6. Dynamic Smart Alerts & Study Coach
* **Weekly Target Shortfall Alerts:** Calculates exact remaining hours needed to hit the weekly target (e.g., *"You’re X hours short of this week’s target"*).
* **Subject Neglect Reminders:** Flags any subject untouched for 3 or more days (e.g., *"You haven’t studied Science for 4 days. Time to revise it!"*) and clears automatically once a recent session is logged.
* **Actionable Study Coach:** Recommends which subject to prioritize next based on neglect gaps and low confidence ratings.

---

## Additional Gamification & Active-Recall Features

* **Duolingo-Inspired Streak Flame & Milestones:** Tracks consecutive study days, ignites an animated flame badge once a session is logged today, and tracks progress across `3d Spark`, `7d Blaze`, `14d Inferno`, and `30d Legend` milestones.
* **XP, Student Ranks & Daily Quests:** Awards `+2 XP` per minute studied and `+25 XP` per verified flashcard pass, leveling up through ranks (`Beginner` → `Consistent` → `Scholar` → `Exam Legend`) alongside 3 auto-updating daily quests.
* **Subject Readiness % (Study + Proof-by-Test):** Calculates a `0%–100%` readiness score per subject combining honest study-session time/confidence (up to `60%`) with verified self-test passes (up to `+40%`).
* **Custom Flashcard Self-Test:** Allows students to create custom Q&A flashcards per subject, type their answer, flip to check against the saved answer, and self-grade to earn readiness proof points and XP.
* **Exam Timetable & Countdown:** Lets students set an exam date countdown and add weekly study slots with a **"Focus Now"** button that loads the scheduled subject, topic, and duration directly into the quick-log form.

---

## Tech Stack

* **Frontend:** HTML5, CSS3 (Responsive Grid & Flexbox, Dark UI)
* **Logic & Persistence:** Vanilla JavaScript (ES6+), Browser `localStorage`, Web Audio API
* **Data Visualization:** Chart.js (v4 via CDN)

---


## Disclaimer
All preloaded study logs, schedules, and flashcard questions are fictional sample data generated for demonstration purposes.

## How to Run Locally
1. Clone or download this repository:
https://github.com/piresjoshua1207/app-trial-5.git


app-trial-5/
├── index.html   # Complete self-contained application (UI, styles, and logic)
└── README.md    # Project documentation and feature guide




1. Clone or download this repository:
   ```bash
   git clone [https://github.com/piresjoshua1207/app-trial-2.git](https://github.com/piresjoshua1207/app-trial-2.git)
