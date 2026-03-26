# Requirements Document

## Introduction

A single-file web application (HTML + CSS + JavaScript) that helps women track their menstrual cycle, understand hormonal phases, manage symptoms, and maintain a healthy lifestyle. The app runs entirely in the browser with no backend or external dependencies.

## Glossary

- **App**: The Women's Health Tracker single-file web application
- **Cycle_Tracker**: The component responsible for date input, cycle calculation, and phase detection
- **Phase_Display**: The component that renders the four menstrual phases with date ranges
- **Symptom_Section**: The section listing PMS symptoms and awareness tips
- **Food_Section**: The section displaying food and nutrition recommendations
- **Mood_Section**: The section providing mood swing management strategies
- **Lifestyle_Section**: The section covering healthy lifestyle tips for regular cycles
- **Exercise_Section**: The section listing recommended exercises by name
- **Cramp_Section**: The section covering natural (pill-free) cramp relief methods
- **Last_Period_Date**: The user-entered date of the most recent menstruation start
- **Cycle_Length**: The assumed default cycle duration of 28 days
- **Current_Phase**: The menstrual phase active on today's date based on Last_Period_Date

---

## Requirements

### Requirement 1: Application Structure

**User Story:** As a user, I want a well-organized single-page app, so that I can navigate all health sections easily without leaving the page.

#### Acceptance Criteria

1. THE App SHALL be delivered as a single `.html` file containing all HTML, CSS, and JavaScript inline.
2. THE App SHALL display a header with the title "Women's Health Tracker" at the top of the page.
3. THE App SHALL organize content into clearly labeled sections or tab-based navigation covering: Cycle Tracker, Phases, Symptoms, Food, Mood, Lifestyle, Exercise, and Cramp Relief.
4. THE App SHALL be visually appealing with a cohesive color scheme appropriate for a women's health context.
5. THE App SHALL be responsive and usable on both desktop and mobile screen sizes.

---

### Requirement 2: Cycle Tracking

**User Story:** As a user, I want to enter my last period start date, so that the app can calculate my next expected period and show me where I am in my cycle.

#### Acceptance Criteria

1. THE Cycle_Tracker SHALL provide a date input field for the user to enter the Last_Period_Date.
2. WHEN the user submits the Last_Period_Date, THE Cycle_Tracker SHALL calculate the next expected period date by adding 28 days to the Last_Period_Date.
3. WHEN the user submits the Last_Period_Date, THE Cycle_Tracker SHALL display the next expected period date in a human-readable format (e.g., "Monday, July 14, 2025").
4. WHEN the user submits the Last_Period_Date, THE Cycle_Tracker SHALL display the number of days remaining until the next period.
5. IF the user submits an empty or invalid date, THEN THE Cycle_Tracker SHALL display an inline error message prompting the user to enter a valid date.

---

### Requirement 3: Menstrual Phase Detection and Display

**User Story:** As a user, I want to see which phase of my cycle I am currently in and the date ranges for all four phases, so that I can understand my body better.

#### Acceptance Criteria

1. WHEN the user submits the Last_Period_Date, THE Phase_Display SHALL calculate and display all four phases — Menstrual (days 1–5), Follicular (days 6–13), Ovulation (days 14–16), and Luteal (days 17–28) — with their corresponding date ranges derived from the Last_Period_Date.
2. WHEN the user submits the Last_Period_Date, THE Phase_Display SHALL identify the Current_Phase based on today's date relative to the Last_Period_Date.
3. THE Phase_Display SHALL visually highlight the Current_Phase to distinguish it from the other phases.
4. IF today's date falls outside the current 28-day cycle window, THEN THE Phase_Display SHALL indicate that the user is between cycles or in the next cycle.

---

### Requirement 4: PMS Symptoms Awareness

**User Story:** As a user, I want to see a list of common PMS symptoms and tips to manage them, so that I can recognize and prepare for premenstrual changes.

#### Acceptance Criteria

1. THE Symptom_Section SHALL display a list of at least 6 common PMS symptoms (e.g., bloating, mood changes, fatigue, headaches, breast tenderness, cramps).
2. THE Symptom_Section SHALL display at least 4 actionable awareness and management tips alongside the symptom list.
3. THE Symptom_Section SHALL present symptoms and tips in a readable, scannable format (e.g., cards or bullet lists with icons).

---

### Requirement 5: Healthy Food Recommendations

**User Story:** As a user, I want food suggestions that support menstrual health, so that I can make better dietary choices throughout my cycle.

#### Acceptance Criteria

1. THE Food_Section SHALL list at least 8 specific foods beneficial for menstrual health, including vegetables and fruits (e.g., spinach, bananas, berries, broccoli, avocado).
2. THE Food_Section SHALL include a brief description of the benefit each food provides (e.g., "Spinach — rich in iron, helps replenish blood loss").
3. THE Food_Section SHALL organize recommendations in a visually distinct format such as a grid of cards or an illustrated list.

---

### Requirement 6: Mood Swing Management

**User Story:** As a user, I want strategies for managing mood swings, so that I can maintain emotional balance during hormonal changes.

#### Acceptance Criteria

1. THE Mood_Section SHALL include at least 3 mood management strategies covering meditation, daily exercise, and healthy eating.
2. THE Mood_Section SHALL provide a brief, actionable description for each strategy (e.g., "5-minute breathing meditation before bed").
3. THE Mood_Section SHALL present strategies in a card or step-based layout for easy reading.

---

### Requirement 7: Healthy Lifestyle Tips

**User Story:** As a user, I want lifestyle guidance for maintaining regular cycles, so that I can build habits that support my overall menstrual health.

#### Acceptance Criteria

1. THE Lifestyle_Section SHALL display at least 5 healthy lifestyle tips relevant to menstrual regularity (e.g., consistent sleep schedule, hydration, stress reduction).
2. THE Lifestyle_Section SHALL present each tip with a short explanatory sentence.

---

### Requirement 8: Exercise Recommendations

**User Story:** As a user, I want to know which exercises are beneficial during my cycle, so that I can stay active in a way that supports my health.

#### Acceptance Criteria

1. THE Exercise_Section SHALL list at least 5 specific exercises by name (e.g., yoga, walking, swimming, light stretching, Pilates).
2. THE Exercise_Section SHALL include a one-sentence description of the benefit of each exercise in the context of menstrual health.

---

### Requirement 9: Natural Cramp Relief

**User Story:** As a user, I want natural, pill-free methods to relieve menstrual cramps, so that I can manage pain without medication.

#### Acceptance Criteria

1. THE Cramp_Section SHALL list at least 4 natural cramp relief methods, explicitly including: heating pad or hot water bag, dark chocolate, and specific exercises (e.g., child's pose, cat-cow stretch).
2. THE Cramp_Section SHALL include a brief description of how each remedy works or how to apply it.
3. THE Cramp_Section SHALL display a visible note emphasizing the pill-free, natural approach.
4. THE Cramp_Section SHALL NOT recommend any pharmaceutical medications or supplements requiring a prescription.

---

### Requirement 10: PCOS/PCOD Awareness

**User Story:** As a user, I want to be informed when my cycle appears irregular and learn about PCOS/PCOD and lifestyle-first management, so that I can take proactive steps toward better health.

#### Acceptance Criteria

1. WHEN the calculated next period date has passed by more than 7 days and no new Last_Period_Date has been entered, THE Cycle_Tracker SHALL display a gentle advisory message recommending the user consult a doctor to rule out underlying conditions.
2. THE App SHALL include a dedicated PCOS/PCOD Awareness section that explains what PCOS (Polycystic Ovary Syndrome) and PCOD (Polycystic Ovarian Disease) are and lists at least 5 common signs (e.g., irregular periods, weight gain, acne, excess hair growth, fatigue).
3. THE App SHALL emphasize a lifestyle-first approach by displaying the following recommendations prominently: daily walking, early sleep and early wake-up, healthy food choices, avoiding junk food, and regular exercise.
4. THE App SHALL display a note that doctor-prescribed medication is a valid option but that sustainable lifestyle changes are the primary and preferred path to managing PCOS/PCOD.
5. THE App SHALL display the motivational message "Change your lifestyle and be healthy" within the PCOS/PCOD Awareness section.
6. IF the user's cycle irregularity advisory is shown, THEN THE App SHALL include a link or scroll anchor to the PCOS/PCOD Awareness section so the user can read more without searching.
