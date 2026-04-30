# Science Based Lifter — Python OOP Project

A Python object oriented programming project that models a science based lifter named Steve. The program tracks training stats, calculates nutrition targets using evidence based formulas, evaluates recovery, and determines if an athlete is ready to train.

---

## Overview

This project applies real exercise science and nutrition principles inside a Python class. It demonstrates how object oriented programming can model real world systems — in this case an athlete's full training profile including readiness, nutrition, recovery, and strength progression.

---

## Features

| Feature | Description |
|---|---|
| TDEE Calculator | Calculates total daily energy expenditure using Mifflin St Jeor BMR formula and activity multiplier |
| Macro Calculator | Calculates protein, fat, and carb targets based on bodyweight and remaining calorie budget |
| Calorie Adjuster | Adjusts calories based on goal — cut, bulk, or maintain |
| Recovery Checker | Evaluates sleep, steps, and calorie deficit to determine recovery status |
| Lift Logger | Tracks and updates current lifting stats with progression feedback |
| Readiness Checker | Checks caffeine, pre workout carbs, hydration, and warmup status |
| Training Report | Generates a formatted report of all stats, nutrition, recovery, and readiness |

---

## Science Behind the Calculations

### BMR — Mifflin St Jeor Formula
```
BMR = 10 * weight + 6.25 * height - 5 * age + 5
```

### TDEE — Activity Multiplier
| Training Days | Multiplier |
|---|---|
| 0-1 days | 1.2 (Sedentary) |
| 2-3 days | 1.375 (Lightly Active) |
| 4-5 days | 1.55 (Moderately Active) |
| 6+ days | 1.725 (Very Active) |

### Macros — Per Pound of Bodyweight
| Macro | Target | Calories per gram |
|---|---|---|
| Protein | 0.8g per lb | 4 |
| Fats | 0.3g per lb | 9 |
| Carbs | Remaining calories | 4 |

### Calorie Adjustment
| Goal | Adjustment |
|---|---|
| Cut | TDEE - 500 calories |
| Bulk | TDEE + 250 calories |
| Maintain | TDEE |

---

## Project Structure

```
science-based-lifter/
│
├── steve.py        # Main Steve class and all methods
└── README.md       # Project documentation
```

---

## How to Run

**1. Clone the repository**
```bash
git clone https://github.com/StephenThang/science-based-lifter.git
cd science-based-lifter
```

**2. Make sure Python is installed**
```bash
python --version
```
Requires Python 3.10 or higher.

**3. Run the program**
```bash
python steve.py
```

**4. Expected output**
```
Enter weight for Squat: 225
Squat updated: 0lbs -> 225lbs
Enter weight for Bench: 185
Bench updated: 0lbs -> 185lbs
Enter weight for Deadlift: 315
Deadlift updated: 0lbs -> 315lbs
Enter weight for OHP: 135
OHP updated: 0lbs -> 135lbs
Enter weight for Row: 155
Row updated: 0lbs -> 155lbs

==================================================
         ATHLETE TRAINING REPORT
==================================================
  Name:     Steve
  Age:      25
  Weight:   180lbs
  Height:   70in
  Goal:     BULK

--- TRAINING ---
  Program:       5/3/1
  Training Days: 4 days/week

--- CURRENT LIFTS ---
  Squat: 225lbs
  Bench: 185lbs
  Deadlift: 315lbs
  OHP: 135lbs
  Row: 155lbs

--- NUTRITION ---
  TDEE:     2850 calories
  Target:   3100 calories
  Protein:  144g
  Fats:     54g
  Carbs:    409g

--- RECOVERY ---
  Sleep:    8 hours
  Steps:    9000
  ✅ Recovery is optimal

--- SHIFT READINESS ---
  ✅ Pre Workout Carbs
  ✅ Hydrated
  ✅ Warmed Up

  🟢 READY TO TRAIN
==================================================
```

---

## Methods

| Method | Description |
|---|---|
| `get_stats()` | Returns dictionary of all athlete attributes |
| `is_ready_to_train()` | Returns True if all readiness conditions are met |
| `check_missing()` | Returns list of missing or zero value attributes |
| `calculate_bmi()` | Calculates BMI from weight and height |
| `calculate_bmr()` | Calculates basal metabolic rate using Mifflin St Jeor |
| `calculate_tdee()` | Multiplies BMR by activity level multiplier |
| `check_macros()` | Returns protein, fat, and carb targets |
| `check_recovery()` | Evaluates sleep, steps, and deficit for recovery status |
| `adjust_calories()` | Sets calorie target based on cut, bulk, or maintain goal |
| `log_lift()` | Updates current lift weights and reports progression |
| `__str__()` | Returns full formatted athlete training report |

---

## Skills Demonstrated

- Python object oriented programming
- Evidence based exercise science and nutrition formulas
- Dictionary and list manipulation
- Conditional logic and method chaining
- Formatted report generation
- Interactive user input with `input()`

---

## Author

**Stephen Vanlian Thang**
Dual B.S. Psychology & Information Science (Cybersecurity) — University of Maryland
Certified Ethical Hacker (CEH)
[Portfolio](https://StephenThang.github.io) | [LinkedIn](https://www.linkedin.com/in/stephen-thang-743338264/)
