Project Summary Report

Rungta International Skills University \| School of Computer Science and Engineering \| B.Tech CSE

|               |                                  |
|---------------|----------------------------------|
| **Field**     | **Details**                      |
| PS No.        | 96                               |
| Project Title | Attendance Percentage Predictor  |
| Language      | Python 3                         |
| Concepts      | Pandas, NumPy, Regression Basics |
| Source File   | attendance_predictor.py          |

# 1. Problem Statement

Use weekly attendance percentages to fit a straight line with np.polyfit and predict attendance for a future week (limited to 0-100). At least 2 weeks of data are needed. Show "Safe" if the predicted value is 75 or more, else "Warning: below 75%".

# 2. Introduction

Many institutions require students to maintain at least 75% attendance. This project helps a student estimate whether their attendance will stay above that limit in a future week by looking at the trend of their past weekly attendance. The trend is modelled as a straight line (simple linear regression) and extended to the week of interest.

# 3. Objectives

- Accept weekly attendance data from the user or from a CSV file.

- Validate the input (at least 2 weeks, every value between 0 and 100).

- Fit a straight line using np.polyfit and obtain the slope and intercept.

- Predict attendance for a chosen future week and cap it between 0 and 100.

- Display "Safe" or "Warning: below 75%" depending on the prediction.

# 4. Concepts Used

## 4.1 Linear Regression

A straight line is described by y = m x + c, where m is the slope (change in attendance per week) and c is the intercept (value at week 0). np.polyfit(weeks, attendance, 1) finds the m and c that best fit the data using the least squares method. A negative slope means attendance is falling; a positive slope means it is rising.

## 4.2 NumPy

NumPy provides np.polyfit for fitting the line to the data.

## 4.3 Pandas

Pandas is used to read weekly attendance from a CSV file (pd.read_csv) with the columns Week and Attendance.

# 5. Algorithm

1.  Start the program and ask the user to choose manual input or CSV input.

2.  Read the weeks and the attendance values.

3.  If fewer than 2 weeks are given, print "At least 2 weeks of data are required." and stop.

4.  If any attendance value is below 0 or above 100, print "Attendance must be between 0 and 100." and stop.

5.  Ask for the future week to predict.

6.  Compute slope and intercept with np.polyfit(weeks, attendance, 1).

7.  Predict: attendance = slope x week + intercept, then limit it to the range 0-100.

8.  Print slope, intercept and the predicted attendance.

9.  If the prediction is 75 or more print "Safe", otherwise print "Warning: below 75%".

# 6. How to Run

- Install the libraries: pip install numpy pandas

- Run the program: python attendance_predictor.py

- Choose option 1 and type values separated by commas (for example 90,88,86,84,82), or choose option 2 and give the path of a CSV file.

# 7. Test Cases and Output

The program was run with each of the four test cases from the problem statement. Terminal output for each is shown below.

## Test Case 1: Normal Input

Input: Weeks 1-5, Attendance 90, 88, 86, 84, 82; predict for week 10.

Expected: Slope -2.00 \| Intercept 92.00, Predicted attendance for week 10: 72.00%, Warning: below 75%.

![Terminal output for tc1](media/02721e23f5082f08a1e4648869d859e0204b1dd9.png)

**Result: Pass**

## Test Case 2: Boundary / Minimum Input

Input: Weeks 1-2, Attendance 90, 80; predict for week 3.

Expected: Slope -10.00 \| Intercept 100.00, Predicted attendance for week 3: 70.00%, Warning: below 75%.

![Terminal output for tc2](media/460d1bd80181e2125551c5e07bfdd35d51c72415.png)

**Result: Pass**

## Test Case 3: Invalid Input

\(a\) Week 1 only, Attendance 90. Expected: At least 2 weeks of data are required.

![Terminal output for tc3a](media/56f3f90e302264793ee2d56649f4a166635fd8c1.png)

\(b\) Weeks 1-3, Attendance 90, 105, 80. Expected: Attendance must be between 0 and 100.

![Terminal output for tc3b](media/bb3061362a9253d9b38e120d1710758c0966fae9.png)

**Result: Pass**

## Test Case 4: Different Valid Scenario

Input: Weeks 1-5, Attendance 70, 74, 78, 82, 86; predict for week 9.

Expected: Slope 4.00 \| Intercept 66.00, Predicted attendance for week 9: 100.00% (capped at 100), Safe.

![Terminal output for tc4](media/fba963d27b960cb650df7737662fa7b778e28c29.png)

**Result: Pass**

## Test Summary

|          |                           |                           |            |
|----------|---------------------------|---------------------------|------------|
| **Test** | **Expected**              | **Actual**                | **Status** |
| 1        | 72.00%, Warning           | 72.00%, Warning           | Pass       |
| 2        | 70.00%, Warning           | 70.00%, Warning           | Pass       |
| 3(a)     | At least 2 weeks required | At least 2 weeks required | Pass       |
| 3(b)     | Must be between 0 and 100 | Must be between 0 and 100 | Pass       |
| 4        | 100.00% (capped), Safe    | 100.00% (capped), Safe    | Pass       |

# 8. Limitations

- A straight line is a simple model; real attendance may not follow a perfect trend.

- Predictions become less reliable for weeks far in the future.

- Only attendance and week number are considered; holidays or exams are not.

# 9. Conclusion

The Attendance Percentage Predictor fits a straight line to weekly attendance, validates input, predicts future attendance within 0-100 and gives a clear Safe or Warning message. All four test cases gave the expected output.

# Appendix: Source Code

```python
# Attendance Percentage Predictor
# Uses np.polyfit to fit a straight line on weekly attendance
# and predicts attendance for a future week.

import numpy as np
import pandas as pd

# ---------- Step 1: Take input ----------
print("Attendance Percentage Predictor")
print("1. Enter data manually")
print("2. Load data from CSV file (columns: Week, Attendance)")
choice = input("Choose option (1/2): ").strip()

if choice == "2":
    path = input("Enter CSV file path: ").strip()
    try:
        df = pd.read_csv(path)
    except Exception:
        print("Could not read the CSV file.")
        raise SystemExit
    weeks = df["Week"].tolist()
    attendance = df["Attendance"].tolist()
else:
    weeks_in = input("Enter week numbers (comma separated, e.g. 1,2,3,4,5): ")
    att_in = input("Enter attendance % (comma separated, e.g. 90,88,86,84,82): ")
    try:
        weeks = [float(x) for x in weeks_in.split(",")]
        attendance = [float(x) for x in att_in.split(",")]
    except ValueError:
        print("Please enter numbers only.")
        raise SystemExit

# ---------- Step 2: Validate ----------
if len(weeks) < 2 or len(attendance) < 2:
    print("At least 2 weeks of data are required.")
    raise SystemExit

if len(weeks) != len(attendance):
    print("Number of weeks and attendance values must match.")
    raise SystemExit

for a in attendance:
    if a < 0 or a > 100:
        print("Attendance must be between 0 and 100.")
        raise SystemExit

try:
    future_week = float(input("Predict for week: "))
except ValueError:
    print("Week must be a number.")
    raise SystemExit

# ---------- Step 3: Fit a straight line ----------
slope, intercept = np.polyfit(weeks, attendance, 1)

# ---------- Step 4: Predict (limit 0-100) ----------
predicted = slope * future_week + intercept
predicted = max(0, min(100, predicted))

# ---------- Step 5: Show result ----------
# +0.0 avoids printing "-0.00"
print()
print(f"Slope: {slope + 0.0:.2f} | Intercept: {intercept + 0.0:.2f}")
print(f"Predicted attendance for week {int(future_week)}: {predicted:.2f}%")
if predicted >= 75:
    print("Safe")
else:
    print("Warning: below 75%")
```
