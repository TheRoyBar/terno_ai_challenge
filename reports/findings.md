# Findings: Can Routine Intake Data Identify High-Cost Patients?

Companion to `notebook.ipynb` (seeded, fully reproducible). Data: 50 patients; Age, BMI, SmokingStatus, ChronicCondition → AnnualCost. High-cost = top 20% (10 patients, cost ≥ $12,287).

## Bottom line

**Do not build a cost-prediction system on intake data. Collect better data first, and run a low-cost rule-based pilot in the meantime to generate that data.** The four intake variables show at most a faint signal that does not survive out-of-sample testing, and the top-10 list is not distinguishable from random selection.

| Question | Answer | Key evidence |
|---|---|---|
| Does a model beat the mean out-of-sample? | **No** | OLS RMSE $2,640 vs $2,611 for the mean; R² −0.07 vs −0.05 |
| Does the top-10 beat random (2 hits)? | **Not detectably** | 2–3 hits on average; ≥ 5 needed (p < 0.05); best AUC ≈ 0.55, CI ≈ 0.30–0.78 |
| How much more intake-only data? | **~170–200 patients just to beat the mean; never enough to triage well** | precision plateaus near 0.32 (1.6× random) even at 3,200 patients |
| What would fix it? | **A stronger predictor** (prior cost, utilisation) | in an assumed R² = 0.30 scenario, ~100 patients reach 2× random precision |

## 1. Exploratory analysis

- Cost is mildly right-skewed (skew 0.40), mean $10,081, SD $2,576 (CV 0.26). The 10 high-cost patients account for 27% of total cost.
- Group differences are small relative to the spread:

| Variable | Effect | 95% bootstrap CI | p (raw) | p (Bonferroni ×4) | Stand-alone AUC for high-cost |
|---|---|---|---|---|---|
| Smoker | +$806 mean diff | −$560 to +$2,190 | 0.31 | 1.00 | 0.58 |
| Chronic condition | +$1,154 mean diff | −$136 to +$2,536 | 0.16 | 0.64 | 0.60 |
| Age | Spearman ρ = 0.23 | −0.07 to 0.48 | 0.11 | 0.44 | 0.61 |
| BMI | Spearman ρ = −0.09 | −0.39 to 0.20 | 0.52 | 1.00 | 0.46 |

- High-cost rate: smokers 24% vs non-smokers 14%; chronic 26% vs not chronic 13%. Directionally sensible, but based on 3 vs 7 patients per cell.
- Linear model on all four variables: in-sample R² = 0.144, adjusted R² = 0.068, overall F-test p = 0.129.

![EDA](figures/fig1_eda.png)

## 2. Baseline vs. model (out-of-sample)

5-fold CV repeated 30 times, predictions pooled per repeat. R² uses the same total variance for every model, so the mean baseline is slightly negative.

| Model | RMSE | MAE | R² | Beats baseline on all 3 metrics (share of repeats) |
|---|---|---|---|---|
| Mean baseline | $2,611 | $2,123 | −0.049 | n/a |
| OLS | $2,640 | $2,122 | −0.072 | 37% |
| Ridge | $2,633 | $2,140 | −0.066 | 30% |
| Random Forest | $2,631 | $2,131 | −0.065 | 37% |
| Gradient Boosting | $2,806 | $2,240 | −0.213 | 7% |

- **The data-value test is not passed.** No model beats the mean; flexible models are worse.
- Over-fitting is visible: OLS in-sample R² 0.144 becomes −0.072 out-of-sample.
- Permutation test (shuffle cost, repeat the whole CV): OLS p = 0.10, Ridge p = 0.43. OLS is slightly less bad than pure noise would be, which is consistent with a faint real signal that is too weak to exploit at n = 50.

![Data value](figures/fig2_data_value.png)

## 3. Top-10 triage vs. random

Random selection gives 2 expected hits. By the hypergeometric test, **5 or more hits** are needed for p < 0.05 (P(≥4) = 0.097, P(≥5) = 0.018).

| Model (out-of-fold scores) | Mean hits | Range | Repeats with ≥ 5 hits | Consensus hits | Hypergeometric p | Consensus AUC (95% CI) |
|---|---|---|---|---|---|---|
| OLS | 3.2 | 2–4 | 0% | 3 | 0.31 | 0.53 (0.30–0.76) |
| Ridge | 1.9 | 1–3 | 0% | 3 | 0.31 | 0.45 (0.23–0.68) |
| Random Forest | 3.2 | 1–4 | 0% | 3 | 0.31 | 0.55 (0.30–0.78) |
| Gradient Boosting | 2.9 | 1–4 | 0% | 3 | 0.31 | 0.55 (0.31–0.78) |

Simple pre-specified rules (no fitting):

| Rule | Mean hits in top-10 | AUC |
|---|---|---|
| Age only | 3.5 | 0.61 |
| Chronic first, then age | 4.0 | 0.64 |
| Points: smoker + chronic + age ≥ 65 | 4.5 | 0.67 |

These rules were chosen after seeing the exploratory analysis, so their results are optimistic and unvalidated.

**The test has low power.** In a simulation with a known true AUC, a 50-patient test passes (≥ 5 hits) with probability 10% at AUC 0.6, 31% at 0.7, 70% at 0.8 and 97% at 0.9. A failed test here therefore means "no evidence of ranking skill", not "proof there is none".

![Triage](figures/fig3_triage.png)

## 4. Data requirements

- **Learning curve:** out-of-sample R² improves from about −0.4 (20 patients) to −0.07 (50 patients) but is still below zero, so more rows help slowly.
- **F-test power (80%, 4 predictors):** 170 patients if the true R² is the adjusted 0.068; 76 if it is the optimistic raw 0.144; 33 at R² = 0.30.
- **Simulation (model must beat the mean out-of-sample in ≥ 80% of trials; precision in top 20% of ranking, random = 0.20):**

| Scenario (true R²) | n to reliably beat the mean | n for precision ≥ 0.40 (2× random) | Precision plateau |
|---|---|---|---|
| Intake only, 0.07 (adjusted) | 200 | not reached by 3,200 | ≈ 0.32 |
| Intake only, 0.14 (raw, optimistic) | 100 | not reached by 3,200 | ≈ 0.38 |
| Intake + stronger predictor, 0.30 (assumed) | 50 | 100 | ≈ 0.46 |
| Intake + stronger predictor, 0.50 (assumed) | 50 | 50 | ≈ 0.57 |

- **Interpretation:** more rows of the same four variables cannot fix a weak signal. A stronger predictor can. The "stronger predictor" rows are assumptions to be checked, not estimates from this dataset.
- **Which variables:** the dataset cannot rank candidate variables. Domain-knowledge suggestions: prior-year cost, ED visits and admissions, number and type of chronic conditions, medication count.
- **How many:** at least a few hundred patients (≥ 300 is a judgment call that leaves room for a hold-out set).

![Sample size](figures/fig4_sample_size.png)

## 5. Recommendation to leadership

1. **Do not fund the full prediction system yet.** Intake data does not beat the mean out-of-sample and cannot support a defensible triage list.
2. **Collect richer data for at least a few hundred patients** (prior-year cost, utilisation, condition count and type, medications) before any build decision.
3. **Pilot a simple rule in the meantime** (points for smoker, chronic condition, age ≥ 65) and record each called patient's realised cost. It costs almost nothing, is at worst close to random, and yields the labelled outcomes needed for a properly powered evaluation. Do not describe it as validated triage.
4. **Re-run the notebook on the larger dataset**, using the same pass criteria: beat the mean on out-of-sample RMSE, MAE and R²; top-10 hits significantly above chance (≥ 5 of 10 at n = 50, or the equivalent precision at larger scale).

## Limitations

- n = 50 from a single sample; all estimates are noisy (see CIs).
- One-year cost only; no time dimension or prior-year information.
- The top-10 test mirrors the 10-of-50 design. In a larger panel, choosing 10 from hundreds is a harder tail-selection problem.
- Simulations assume linear signal and Gaussian noise; the extra-variable scenarios are assumed effect sizes.
- Rule-based results were chosen after exploratory analysis and are optimistic.
