# Burn a K on Workout Day — Six Sigma DMAIC Project

**Course:** MBC-638 — Applied Statistics & Process Improvement  
**Methodology:** Six Sigma DMAIC · Regression · Hypothesis Testing  
**Tools:** Excel · Apple Watch · Fitbod · Statistics

## Result

> **+200 calories/day improvement. One-tailed t-test: t = 3.82, p = 0.0006.**  
> Baseline σ quality level: 1.7 → Improvement phase: 0 defects in 9 observed days (≥6σ observed).

---

## Problem Statement

*"Exercise is inconsistent in timing and type, affecting calories burned and progress toward fitness goals."*

**Goal:** Establish a consistent workout process that ensures ≥1,000 calories burned on every workout day.  
**Scope:** Personal fitness project, ~120-day timeframe, 33 baseline observations + 9 improvement observations.

---

## Storyboard (One-Page Summary)

![DMAIC Storyboard](images/dmaic_storyboard.jpg)

---

## DEFINE

The current workout process contained too many decision points — whether to work out at 5am, 9am, afternoon, or evening — creating repeated opportunities to skip or defer exercise. Timing was driven by family schedule and daily obligations rather than a structured plan.

**Key Metrics Tracked:**
| Metric | Source |
|---|---|
| Calories burned for the day (target) | Apple Watch |
| Calories burned during exercise | Fitbod / Fitness App |
| Minutes exercised | Apple Watch |
| Steps per day | Apple Watch |
| Workout type | Fitbod / Fitness App |
| Time of day | Daily log |

**Baseline (n = 33):**
- Mean daily calories: **1,004 cal/day**
- Standard deviation: **180.25 cal**
- 2σ lower bound: **643 cal/day** — far below the 1,000 cal goal
- Sigma Quality Level: **1.7σ**

---

## MEASURE

Data collected daily via Apple Watch and Fitbod app, manually logged to Excel at end of day. Sample size of 33 meets the threshold for t-test validity (n ≥ 30).

**Sigma Quality Level Calculation:**
- Defect opportunity: 1 per workout day (fail to reach 1,000 cal)
- Total units: 33
- Total defects: 15
- DPMO: 450,000
- **SQL: 1.7σ**

Margin of error at 90% CI with n = 33: **±52 calories**

---

## ANALYZE

### Simple Linear Regression
**X = calories burned during exercise → Y = total daily calories burned**

![Regression Analysis](images/dmaic_regression.jpg)

- **R² = 0.77** — workout calories explain 77% of daily calorie variation
- **Equation:** ŷ = 545.76 + 0.85x
- Intercept (545.76): predicted daily burn on a non-workout day
- Slope (0.85): each workout calorie adds 0.85 to daily total

**Example:** Burn 600 calories during workout → predicted daily total = 545.76 + (0.85 × 600) = **1,056 cal ✓**

### Multilinear Regression (R² = 0.953)
Key findings from model with workout type, time of day, steps, and workout calories:

1. **Workout type matters most** — Cardio burns ~192 fewer daily calories than combo; strength burns ~74 more than combo
2. **Steps add up** — each 1,000 steps ≈ +39 calories
3. **Workout calories are a strong driver** — each exercise calorie adds 0.75 to daily total
4. **Time of day** — afternoon workouts burn ~55 fewer calories than 5:15am; morning/evening show no significant difference from early morning

**Conclusion:** Favor strength or combo workouts at 5:15am, maximize workout calorie burn, and supplement with daily steps.

---

## IMPROVE

Implemented structured early-morning workout routine:

**New process:** Wake 5am → Put on watch → Workout at 5:15am → Walk throughout day → Log data → Charge watch

**Caveat:** A knee injury during the project made cardio unsafe. The adapted plan switched to early morning strength-only workouts supplemented by 8,000–10,000 steps/day (~390 calories from 10k steps on workout days).

### Hypothesis Test Results

![Hypothesis Test](images/dmaic_hypothesis_test.jpg)

- **H₀:** μ₁ ≤ μ₀ (new process is no better than baseline)
- **Hₐ:** μ₁ > μ₀ (new process burns more calories)
- Baseline mean: **1,004 cal/day**
- Improvement mean: **1,205 cal/day**
- One-tailed two-sample t-test: **t = 3.82, p = 0.0006**
- **Decision: Reject H₀** — statistically significant improvement at α = 0.05

---

## CONTROL

**0 defects in 9 improvement-phase workout days** (all ≥1,000 cal).  
Observed SQL: ≥6σ (small sample — long-term capability estimated at 2–3σ pending continued data collection).

**Control Plan:**
- 5:00am wake / 5:15am workout — non-negotiable anchor
- Combo workouts (strength + cardio) when knee fully healed
- Daily walks targeting 8,000–10,000 steps
- End-of-day Apple Watch + Fitbod logging for accountability
- Response plan: missed morning → strength-only at next available time; below target → evening brisk walk

---

## Key Takeaway

Early morning structured workouts (strength or combo) significantly increased daily calorie burn by +200 cal/day, validated by a statistically significant hypothesis test (p = 0.0006). The process improvement reduced decision points from 4 potential workout windows to 1 fixed anchor, eliminating the primary source of defects.

---

## Files in This Repo

| File | Description |
|---|---|
| `dmaic_storyboard.pdf` | One-page DMAIC summary (Define → Control) |
| `exercise_log.xlsx` | Raw data: 33 baseline + 9 improvement observations |
| `data_measurement_plan.pptx` | Measure phase: data collection plan and sigma quality level |
| `process_map.pptx` | Define phase: current-state workout day process map |
| `storyboard_slides.pptx` | Full slide deck with all DMAIC phases |

---

*John Apel Jr. | M.S. Applied Data Science, Syracuse University (2025)*
