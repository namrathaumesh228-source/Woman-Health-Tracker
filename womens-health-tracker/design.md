# Design Document

## Overview

The Women's Health Tracker is a single-file web application (`index.html`) with all HTML, CSS, and JavaScript inline. It requires no build step, no backend, and no external dependencies. The entire app runs in the browser and persists the last entered period date in `localStorage`.

---

## Architecture

### Single-File Structure

```
index.html
├── <style>   — all CSS (variables, layout, components, responsive)
├── <body>    — semantic HTML sections
└── <script>  — all JavaScript (state, calculations, DOM updates)
```

### Component Map

| Component | Requirement(s) | Responsibility |
|---|---|---|
| Cycle_Tracker | 2, 10 | Date input, cycle math, irregularity detection |
| Phase_Display | 3 | Four-phase calculation and highlight |
| Symptom_Section | 4 | PMS symptom list and tips |
| Food_Section | 5 | Food cards with benefit descriptions |
| Mood_Section | 6 | Mood strategy cards |
| Lifestyle_Section | 7 | Lifestyle tips |
| Exercise_Section | 8 | Exercise list with descriptions |
| Cramp_Section | 9 | Natural cramp relief methods |
| PCOS_Section | 10 | PCOS/PCOD info, lifestyle-first advice, motivational message |

---

## Data Model

All state lives in a single plain JavaScript object:

```js
const state = {
  lastPeriodDate: Date | null,   // parsed from user input
  todayDate: Date,               // new Date() at load time
  cycleLength: 28,               // fixed default
  irregularityThresholdDays: 7   // days past due before advisory shows
};
```

`lastPeriodDate` is persisted to `localStorage` under the key `"whp_last_period"` so the value survives page refreshes.

---

## Key Calculations

```js
// Next expected period
nextPeriod = lastPeriodDate + 28 days

// Days remaining (can be negative if overdue)
daysRemaining = differenceInDays(nextPeriod, today)

// Current phase (day of cycle = today - lastPeriodDate + 1)
cycleDay = differenceInDays(today, lastPeriodDate) + 1
phase =
  cycleDay 1–5   → Menstrual
  cycleDay 6–13  → Follicular
  cycleDay 14–16 → Ovulation
  cycleDay 17–28 → Luteal
  cycleDay > 28  → Between cycles

// Irregularity flag
isIrregular = daysRemaining < -7   // more than 7 days overdue
```

---

## UI Layout

### Navigation

A sticky top nav with 9 tab buttons. Clicking a tab scrolls the corresponding section into view (smooth scroll). Active tab is highlighted. On mobile the nav wraps into two rows.

### Section Order

1. Cycle Tracker (hero section, always visible)
2. Phases
3. Symptoms
4. Food
5. Mood
6. Lifestyle
7. Exercise
8. Cramp Relief
9. PCOS/PCOD Awareness

### Irregularity Advisory Banner

Rendered inside the Cycle_Tracker result area when `isIrregular === true`:

```
⚠️  Your period appears to be late. Consider consulting a doctor to rule out
    any underlying conditions. [Learn about PCOS/PCOD ↓]
```

The anchor scrolls to the PCOS_Section.

---

## Component Details

### Cycle_Tracker

- Date input (`<input type="date">`) + "Track My Cycle" button
- On submit: validate → calculate → render results + phase highlight
- Results card shows: next period date (formatted), days remaining/overdue, current phase badge
- Irregularity advisory rendered conditionally below results

### Phase_Display

Four phase cards in a horizontal row (2×2 on mobile):
- Menstrual · Follicular · Ovulation · Luteal
- Each card: phase name, day range, calendar date range, short description
- Active phase card gets a colored border + "You are here" badge

### PCOS_Section

Sub-sections:
1. What is PCOS/PCOD — 2-sentence plain-language explanation
2. Common Signs — icon list of ≥5 signs
3. Lifestyle-First Approach — highlighted card with: daily walking, early sleep/wake, healthy food, no junk food, regular exercise
4. Medical Note — small-print note: "Doctor-prescribed medication is a valid option. Lifestyle changes are the primary path."
5. Motivational banner: `"Change your lifestyle and be healthy 🌸"`

---

## Styling

### CSS Custom Properties

```css
:root {
  --color-primary: #e91e8c;
  --color-secondary: #f8bbd0;
  --color-accent: #7b1fa2;
  --color-bg: #fff0f5;
  --color-text: #333;
  --color-card: #ffffff;
  --radius: 12px;
  --shadow: 0 2px 12px rgba(0,0,0,0.08);
}
```

### Responsive Breakpoints

- `≥ 768px` — multi-column grids (2–3 cols for cards)
- `< 768px` — single column, nav wraps

---

## JavaScript Module Structure (inline `<script>`)

```
constants        — PHASES array, FOODS array, SYMPTOMS array, etc.
storage          — load/save lastPeriodDate from localStorage
calculations     — nextPeriod(), cycleDay(), currentPhase(), isIrregular()
render           — renderTracker(), renderPhases(), renderAdvisory()
init             — DOMContentLoaded → load saved date → render if present
events           — form submit, nav tab clicks
```

No classes needed — plain functions operating on the `state` object.

---

## Correctness Properties

1. Round-trip: a date entered by the user, saved to localStorage, and reloaded SHALL produce the same calculated results as the original session.
2. Invariant: `nextPeriodDate` SHALL always equal `lastPeriodDate + 28 days` regardless of the current date.
3. Invariant: exactly one phase card SHALL be highlighted at any given time when a valid `lastPeriodDate` is set and `cycleDay` is within 1–28.
4. Irregularity threshold: the advisory banner SHALL appear if and only if `daysRemaining < -7`.
5. Error condition: submitting an empty or unparseable date SHALL display an error message and SHALL NOT update state or re-render results.
