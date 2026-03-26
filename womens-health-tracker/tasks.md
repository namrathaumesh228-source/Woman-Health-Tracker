# Implementation Plan: Women's Health Tracker

## Overview

Build a single `womens-health-tracker.html` file with all HTML, CSS, and JavaScript inline. No build tools, no dependencies. State persists via `localStorage`. Each task builds incrementally toward a fully wired, working app.

## Tasks

- [x] 1. Create base HTML file with structure, CSS variables, header, and sticky nav
  - Create `womens-health-tracker.html` with `<!DOCTYPE html>`, `<head>`, and `<body>`
  - Add `<style>` block with CSS custom properties: `--color-primary`, `--color-secondary`, `--color-accent`, `--color-bg`, `--color-text`, `--color-card`, `--radius`, `--shadow`
  - Add `<header>` with title "Women's Health Tracker"
  - Add sticky `<nav>` with 9 tab buttons: Cycle Tracker, Phases, Symptoms, Food, Mood, Lifestyle, Exercise, Cramp Relief, PCOS/PCOD
  - Add empty `<section>` placeholders with matching `id` attributes for each nav tab
  - Add base body/layout styles (background color, font, max-width container)
  - _Requirements: 1.1, 1.2, 1.3, 1.4_

- [x] 2. Implement Cycle Tracker section
  - [x] 2.1 Add date input form and "Track My Cycle" button inside `#cycle-tracker` section
    - `<input type="date">` + submit button
    - Inline error message element (hidden by default)
    - Results card element (hidden by default) showing: next period date, days remaining, current phase badge
    - _Requirements: 2.1, 2.3, 2.4_
  - [x] 2.2 Implement JavaScript state object and localStorage helpers
    - Define `state` object with `lastPeriodDate`, `todayDate`, `cycleLength: 28`, `irregularityThresholdDays: 7`
    - Write `saveDate(date)` and `loadDate()` functions using key `"whp_last_period"`
    - _Requirements: 2.1_
  - [x] 2.3 Implement cycle calculation functions
    - `nextPeriod(lastPeriodDate)` → adds 28 days
    - `cycleDay(lastPeriodDate, today)` → `differenceInDays + 1`
    - `daysRemaining(nextPeriod, today)`
    - `isIrregular(daysRemaining)` → `daysRemaining < -7`
    - _Requirements: 2.2, 2.4, 10.1_
  - [x] 2.4 Wire form submit: validate → calculate → render results → save to localStorage
    - On empty/invalid date: show error message, do not update state
    - On valid date: hide error, update state, render results card, save date
    - On page load: call `loadDate()`, if present re-render results
    - _Requirements: 2.2, 2.3, 2.4, 2.5_
  - [ ]* 2.5 Write property test for round-trip localStorage consistency
    - **Property 1: Round-trip consistency** — date saved and reloaded produces identical calculated results
    - **Validates: Requirements 2.2, 2.4**
  - [ ]* 2.6 Write property test for nextPeriod invariant
    - **Property 2: nextPeriodDate always equals lastPeriodDate + 28 days**
    - **Validates: Requirements 2.2**
  - [ ]* 2.7 Write property test for error condition on invalid input
    - **Property 5: Empty/unparseable date must not update state or re-render**
    - **Validates: Requirements 2.5**

- [ ] 3. Checkpoint — Ensure cycle tracking logic is correct
  - Ensure all tests pass, ask the user if questions arise.

- [x] 4. Implement Phase Detection and Display section
  - [x] 4.1 Define `PHASES` constant array with 4 entries: `{ name, dayStart, dayEnd, description }`
    - Menstrual (1–5), Follicular (6–13), Ovulation (14–16), Luteal (17–28)
    - _Requirements: 3.1_
  - [x] 4.2 Implement `currentPhase(cycleDay)` function
    - Returns matching phase object or `null` if `cycleDay > 28`
    - _Requirements: 3.2, 3.4_
  - [x] 4.3 Render four phase cards inside `#phases` section
    - Each card: phase name, day range, calendar date range (derived from `lastPeriodDate`), short description
    - Highlight active phase card with colored border + "You are here" badge
    - If `cycleDay > 28`, show "Between cycles" indicator instead of highlighting any card
    - Call `renderPhases()` from within the existing form submit handler
    - _Requirements: 3.1, 3.2, 3.3, 3.4_
  - [ ]* 4.4 Write property test for exactly-one-phase-highlighted invariant
    - **Property 3: Exactly one phase card highlighted when cycleDay is 1–28**
    - **Validates: Requirements 3.3**

- [x] 5. Implement irregularity advisory banner
  - Add advisory banner element inside Cycle Tracker results area (hidden by default)
  - When `isIrregular === true`, show banner: "⚠️ Your period appears to be late. Consider consulting a doctor to rule out any underlying conditions." with a scroll anchor link to `#pcos` section
  - When `isIrregular === false`, hide banner
  - _Requirements: 10.1, 10.6_
  - [ ]* 5.1 Write property test for irregularity threshold
    - **Property 4: Advisory banner shown if and only if daysRemaining < -7**
    - **Validates: Requirements 10.1**

- [x] 6. Implement PMS Symptoms section
  - Define `SYMPTOMS` array with ≥6 entries (bloating, mood changes, fatigue, headaches, breast tenderness, cramps)
  - Define `TIPS` array with ≥4 actionable management tips
  - Render symptom cards and tip cards inside `#symptoms` section using a card/grid layout with icons
  - _Requirements: 4.1, 4.2, 4.3_

- [x] 7. Implement Healthy Food section
  - Define `FOODS` array with ≥8 entries, each `{ name, benefit, emoji }`
  - Render food cards in a CSS grid inside `#food` section, each showing food name and benefit description
  - _Requirements: 5.1, 5.2, 5.3_

- [x] 8. Implement Mood Swing Management section
  - Define `MOOD_STRATEGIES` array with ≥3 entries covering meditation, daily exercise, healthy eating
  - Each entry: `{ title, description }`
  - Render strategy cards inside `#mood` section
  - _Requirements: 6.1, 6.2, 6.3_

- [x] 9. Implement Healthy Lifestyle Tips section
  - Define `LIFESTYLE_TIPS` array with ≥5 entries, each `{ tip, explanation }`
  - Render tips list inside `#lifestyle` section with short explanatory sentences
  - _Requirements: 7.1, 7.2_

- [x] 10. Implement Exercise Recommendations section
  - Define `EXERCISES` array with ≥5 entries (yoga, walking, swimming, light stretching, Pilates), each `{ name, benefit }`
  - Render exercise cards inside `#exercise` section with one-sentence benefit descriptions
  - _Requirements: 8.1, 8.2_

- [x] 11. Implement Natural Cramp Relief section
  - Define `CRAMP_METHODS` array with ≥4 entries explicitly including: heating pad/hot water bag, dark chocolate, child's pose, cat-cow stretch
  - Each entry: `{ method, description }`
  - Render method cards inside `#cramp-relief` section
  - Add a visible "No pills needed — these are natural remedies" note at the top of the section
  - _Requirements: 9.1, 9.2, 9.3, 9.4_

- [x] 12. Implement PCOS/PCOD Awareness section
  - Add "What is PCOS/PCOD" sub-section with 2-sentence plain-language explanation inside `#pcos` section
  - Add "Common Signs" icon list with ≥5 signs (irregular periods, weight gain, acne, excess hair growth, fatigue)
  - Add "Lifestyle-First Approach" highlighted card: daily walking, early sleep/wake, healthy food, no junk food, regular exercise
  - Add medical note in small print: "Doctor-prescribed medication is a valid option. Lifestyle changes are the primary path."
  - Add motivational banner: "Change your lifestyle and be healthy 🌸"
  - _Requirements: 10.2, 10.3, 10.4, 10.5_

- [ ] 13. Checkpoint — Ensure all sections render correctly
  - Ensure all tests pass, ask the user if questions arise.

- [x] 14. Final polish: responsive CSS, smooth scroll nav, and visual consistency
  - Add `scroll-behavior: smooth` to `html` element
  - Wire nav tab click handlers to `element.scrollIntoView({ behavior: 'smooth' })`
  - Add active tab highlight on scroll using `IntersectionObserver`
  - Add responsive breakpoints: `≥768px` multi-column grids (2–3 cols), `<768px` single column with nav wrapping
  - Ensure consistent card styles, spacing, and color usage across all sections
  - _Requirements: 1.3, 1.4, 1.5_

- [ ] 15. Final checkpoint — Full app review
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- All data (PHASES, FOODS, SYMPTOMS, etc.) is defined as inline JS constants — no fetch calls
- Property tests validate universal correctness properties of the calculation functions
- Each task references specific requirements for traceability
