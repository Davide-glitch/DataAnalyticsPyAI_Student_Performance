# Student Performance Predictor 📊

## Overview

This project measures how study habits change final exam results. Using data on 6,607 students
(`StudentPerformanceFactors.csv`, 19 factors such as study hours, attendance, sleep, previous scores, tutoring and
family background), I built a linear regression model to quantify how much extra effort turns into a better grade.

The goal is to give students and educators concrete, data-backed advice.

```mermaid
flowchart LR
    A["StudentPerformanceFactors.csv<br/>6,607 students, 20 columns"] --> B["Clean: missing values<br/>filled with the most common value"]
    B --> C["Explore: score distribution,<br/>study hours vs score"]
    B --> D["Encode categories<br/>(one-hot)"]
    D --> E["Linear regression<br/>80% train / 20% test"]
    E --> F["Impact per factor<br/>and what-if scenarios"]
```

## 🔍 Key Findings

The model explains about 77% of the variation in exam scores on the test set (R² = 0.77). With every other factor
kept the same:

- **Study Hours:** each additional hour of study adds **+0.29 points** to the final score.
- **Attendance:** each 1% increase in attendance adds **+0.20 points** to the final score.

## 📉 Scenario Analysis

The model then answers "what if this student studied more?":

| Student | Profile | Predicted score | With more study | Gain |
|---|---|---|---|---|
| Struggling | 10 h of study, 60% attendance | 59.41 | 62.34 at 20 h | +2.93 |
| Average | 16 h of study, 70% attendance | 63.15 | 65.79 at 25 h | +2.64 |

## 🛠 Technologies Used

- **Python** and **Jupyter Notebook** for the analysis.
- **Pandas** and **NumPy** for cleaning and preparing the data.
- **Seaborn** and **Matplotlib** for the charts.
- **Scikit-Learn** for the regression model and its evaluation.

## 🚀 How to Run

1. Clone this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn notebook
   ```

3. Open the notebook:

   ```bash
   jupyter notebook analysis.ipynb
   ```
