# Problem Statement

## Title
Can Routine Intake Data Identify High-Cost Patients? A Data-Value and Triage Assessment

## Background
A regional hospital's care-management team can proactively phone only about 10 patients each month. The goal is to reach patients likely to generate unusually high annual costs before those costs occur. Leadership is considering a full cost-prediction system, but building one is expensive. Before investing, they need evidence on whether the intake data they already collect is sufficient.

## Available Data
The dataset contains 50 patient records with five fields:

- **Age:** years
- **BMI:** body mass index
- **Smoking status:** smoker or non-smoker
- **Chronic condition:** yes or no
- **Annual cost:** the target variable, in dollars

## Problem
Leadership must decide whether to invest in a cost-prediction system, and how the care team should select patients to call, when routine intake data is the only available input.

## Research Questions
1. **Data value:** Can age, BMI, smoking status and chronic condition predict annual healthcare cost better than the average? If not, how much more data, and of what kind, would be needed?
2. **Triage:** Even if exact dollar predictions are unreliable, can the same data rank patients well enough that the 10 patients called first include a meaningfully higher share of high-cost patients than a random list would?

## Definitions and Success Criteria
- **High-cost patient:** a patient in the top 20% of annual cost (about 10 of 50).
- **Data-value test:** a model must beat the predict-the-mean baseline on out-of-sample RMSE, MAE and R², measured with repeated cross-validation. In-sample fit is not sufficient.
- **Triage test:** the number of high-cost patients in the top-10 ranked list is compared with the 2 expected from random selection. The difference is tested against chance (hypergeometric test), and ranking quality is reported with AUC.

## Scope and Constraints
- The sample is small (n = 50), so conclusions must account for statistical uncertainty and avoid overfitting.
- Only the four intake variables are used. Prior cost, utilisation and diagnosis data are not available.

## Deliverables
1. Exploratory analysis of cost and its relationship with each intake variable.
2. Baseline versus model comparison using out-of-sample metrics.
3. Top-10 triage evaluation against random selection.
4. Data-requirements recommendation: required sample size and additional variables.
5. Recommendation for hospital leadership: build a system, pilot a simple rule, or collect better data first.
