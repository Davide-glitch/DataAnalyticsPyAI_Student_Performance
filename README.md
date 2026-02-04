# Student Performance Predictor 📊

## Overview

This project analyzes the relationship between student study habits (study hours and attendance) and their final exam performance. Using historical student data, I built a linear regression model to quantify exactly how much effort translates into grade improvements.

The goal is to provide actionable insights for students and educators to improve academic outcomes.

## 🔍 Key Findings

Based on the data analysis, the model identified the following quantitative impacts:

- **Study Hours:** Each additional hour of study results in an increase of **+0.29 points** to the final score.
- **Attendance:** Each 1% increase in attendance results in an increase of **+0.20 points** to the final score.

## 📉 Scenario Analysis

I applied the model to real-world scenarios to demonstrate its utility.

**Example: The "Struggling Student"**

- **Profile:** A student with 10 hours of study time and 60% attendance.
- **Prediction:** The model accurately predicts their current score and calculates the specific hours/attendance needed to reach a passing grade.

## 🛠 Technologies Used

- **Python:** Core programming language.
- **Pandas:** For data manipulation and cleaning.
- **Scikit-Learn / Statsmodels:** For building the regression model.
- **Jupyter Notebook:** For interactive analysis and reporting.

## 🚀 How to Run

1.  Clone this repository.
2.  Install the required libraries:
    ```bash
    pip install pandas matplotlib scikit-learn
    ```
3.  Open the notebook:
    ```bash
    jupyter notebook analysis.ipynb
    ```
