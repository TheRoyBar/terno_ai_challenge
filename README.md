<div align="center">
 
# Can Routine Intake Data Identify High-Cost Patients?
 
### *A Data-Value and Triage Assessment on Healthcare Costs*
 
**Terno AI Internship Challenge** · by [Roy](https://github.com/TheRoyBar)
 
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
 
[Notebook](https://github.com/TheRoyBar/terno_ai_challenge/blob/main/notebook.ipynb) ·
[Blog](https://github.com/TheRoyBar/terno_ai_challenge/blob/main/blog_draft.md) ·
[Problem Statement](https://github.com/TheRoyBar/terno_ai_challenge/tree/main/problem_statement) ·
[Reports](https://github.com/TheRoyBar/terno_ai_challenge/tree/main/reports)
 
</div>
 
---
 
## Table of Contents
 
1. [The Problem](#the-problem)
2. [The Data](#the-data)
3. [Methodology](#methodology)
4. [Key Findings](#key-findings)
5. [Recommendation](#recommendation)
6. [Limitations](#limitations)
7. [Repository Guide](#repository-guide)
8. [Getting Started](#getting-started)
9. [Author](#author)
 
---
 
## The Problem
 
A regional hospital's care-management team can phone only **about 10 patients a month**. The goal is to reach patients *most likely to generate unusually high annual costs* before those costs occur.
 
Leadership is considering a full cost-prediction system, but building one is expensive. Before investing, they need to know whether the intake data they **already collect** is good enough.
 
This project answers two linked questions:
 
| # | Question | Description |
|---|---|---|
| 1 | **Data value** | Can intake data predict annual cost better than *simply guessing the average*? If not, how much more data, and of what kind, is needed? |
| 2 | **Triage** | Even if dollar predictions are unreliable, can the data *rank* patients well enough that the first 10 calls beat a random list? |
 
The formal write-up is in the [problem statement folder](https://github.com/TheRoyBar/terno_ai_challenge/tree/main/problem_statement).
 
---
 
## The Data
 
The dataset (`healthcare_costs.csv`) is in the [`datasets/`](https://github.com/TheRoyBar/terno_ai_challenge/tree/main/datasets) folder and contains **50 patient records** with no missing values.
 
| Column | Description |
|---|---|
| `Age` | Patient age in years |
| `BMI` | Body mass index |
| `SmokingStatus` | *Smoker* or *Non-Smoker* |
| `ChronicCondition` | *Yes* or *No* |
| `AnnualCost` | Annual healthcare cost in dollars (**target**) |
 
> **High-cost definition:** a patient in the **top 20%** of annual cost (at least **$12,232**), which gives 10 patients. A random list of 10 catches **2** on average, which is the benchmark for every triage result.
 
---
 
## Methodology
 
The analysis is in the [notebook](https://github.com/TheRoyBar/terno_ai_challenge/blob/main/notebook.ipynb) and follows five steps:
 
1. **Explore** how cost relates to each intake variable.
2. **Benchmark** against a *predict-the-mean* baseline.
3. **Model** with linear regression, ridge regression and a random forest, evaluated **out of sample** using 5-fold cross-validation repeated 50 times (R², RMSE, MAE).
4. **Test for chance** using a permutation test and a hypergeometric test.
5. **Simulate** larger sample sizes to estimate how much more data would help.
 
---
 
## Key Findings
 
### 1. Intake data does not beat the average
 
| Model | Out-of-sample R² | RMSE |
|---|---|---|
| **Mean baseline** | −0.05 | $2,616 |
| Linear regression | −0.09 | $2,656 |
| Ridge regression | −0.10 | $2,668 |
| Random forest | −0.07 | $2,630 |
 
- **No model beats the baseline.** In-sample R² is 0.14 (adjusted 0.07), but the gain *disappears on unseen data*.
- A chronic condition adds about **$990**, smoking about **$860**, and each year of age about **$36**. BMI contributes nothing. At n = 50, none of these is distinguishable from noise.
 
### 2. Triage is not reliably better than random
 
- Model top-10 lists averaged **about 3** high-cost patients, against **2** expected at random (range 0 to 4).
- Four or more hits happens roughly **10% of the time by luck alone**.
- ***Chronic condition* is the strongest single signal:** 26% of those patients are high-cost versus 13% without, about a **2x lift**. With only 10 high-cost cases, this is *suggestive, not conclusive*.
 
### 3. More rows alone will not fix it
 
| Sample size | Expected R² | Top-20% lift vs. random |
|---|---|---|
| 50 | about −0.03 | 1.3x |
| 200 | about 0.10 | 1.9x |
| 500 | about 0.12 | 1.8x |
| 5,000 | about 0.13 | 1.9x |
 
Performance **plateaus at an R² of about 0.12 to 0.13**. The limit is the *variables*, not the number of patients.
 
---
 
## Recommendation
 
1. **Do not build** a dollar-prediction system on intake data alone.
2. **Pilot a simple triage rule:** prioritise older patients, smokers and those with chronic conditions, and track the hit rate.
3. **Collect richer data** (prior-year cost, utilisation, diagnoses, medications) for **at least 500 patients**, then re-run this evaluation.
 
---
 
## Limitations
 
- **Small sample:** n = 50 with 10 high-cost cases gives very wide confidence intervals.
- **Design choice:** the top-20% cutoff is a choice, and other definitions would shift the numbers.
- **Data realism:** the cost distribution looks *lightly noised or synthetic*. Real cost data is usually right-skewed with a heavy tail.
- **Best-case simulation:** the sample-size projection assumes the estimated effects are true.
 
---
 
## Repository Guide
 
| Path | Contents |
|---|---|
| [`notebook.ipynb`](https://github.com/TheRoyBar/terno_ai_challenge/blob/main/notebook.ipynb) | Full analysis: EDA, models, triage evaluation, simulation |
| [`blog_draft.md`](https://github.com/TheRoyBar/terno_ai_challenge/blob/main/blog_draft.md) | Short blog on the problem, approach and impact |
| [`datasets/`](https://github.com/TheRoyBar/terno_ai_challenge/tree/main/datasets) | Source data (`healthcare_costs.csv`) |
| [`figures/`](https://github.com/TheRoyBar/terno_ai_challenge/tree/main/figures) | Plots generated by the notebook |
| [`problem_statement/`](https://github.com/TheRoyBar/terno_ai_challenge/tree/main/problem_statement) | Formal problem statement |
| [`reports/`](https://github.com/TheRoyBar/terno_ai_challenge/tree/main/reports) | Written findings |
| [`Terno Internship assignment.pdf`](https://github.com/TheRoyBar/terno_ai_challenge/blob/main/Terno%20Internship%20assignment.pdf) | Original assignment brief |
 
---
 
## Getting Started
 
**1. Clone the repository**
 
```bash
git clone https://github.com/TheRoyBar/terno_ai_challenge.git
cd terno_ai_challenge
```
 
**2. Install dependencies**
 
```bash
pip install pandas numpy scikit-learn scipy matplotlib jupyter
```
 
**3. Launch the notebook**
 
```bash
jupyter notebook notebook.ipynb
```
 
Run the cells **top to bottom**.
 
---
 
## Author
 
**Roy** · AI/ML student
GitHub: [@TheRoyBar](https://github.com/TheRoyBar) · Kaggle: [groyshubham](https://www.kaggle.com/groyshubham)
 
