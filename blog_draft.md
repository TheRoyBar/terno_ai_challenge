# Ten Phone Calls, Fifty Patients, and One Honest Answer

Every month, a hospital's care-management team has time for about ten phone calls. Ten patients get a proactive check-in; everyone else waits. The question is who should be on that list.

The ideal list is the patients about to generate unusually high costs, reached early enough to change the outcome. Leadership was considering a full cost-prediction system to find them, but a smarter question came first: is the data we already collect good enough to justify building it?

## What I did

I worked with 50 patient records containing age, BMI, smoking status, chronic condition and annual cost. I asked two questions:

1. Can this data predict cost better than just guessing the average?
2. Even if it cannot predict dollars, can it rank patients well enough that the top ten calls beat a random list?

To avoid fooling myself, I tested every model on patients it had never seen, using repeated cross-validation. I defined "high-cost" as the top 20% of patients, so a random list of ten would catch two on average.

## What I learned

The answer to the first question was no. Linear regression, ridge and a random forest all did slightly worse than the plain average (R² between −0.07 and −0.10). Smoking and chronic conditions pushed costs up by roughly $900 to $1,000, which is the right direction, but with 50 patients that signal was buried in noise.

The triage question was more interesting. The best model's top ten averaged about three high-cost patients against two at random. That looks like a win until you check how often luck alone does that well. It happens about one time in ten, so I could not call it real.

The most useful result came from simulation. Even if the effects I found were exactly right, more patients would only lift performance to an R² of about 0.12. More rows were not the missing piece. Better variables were.

## Why it matters

The lesson is that the most valuable output of a data project is sometimes a decision, not a model. Building a prediction system on weak inputs would have cost the hospital money and given the care team false confidence about who to call.

My recommendation has three parts:

- **Pilot a simple rule.** Prioritise older patients, smokers and those with chronic conditions, and track how often the calls reach high-cost patients.
- **Collect richer data.** Prior-year cost, hospital visits, diagnoses and medications are far stronger predictors than the four fields used here.
- **Re-test with at least 500 patients.** Then decide whether a full system is worth building.

For a care team with ten calls a month, an honest "not yet" is worth more than a confident wrong list.
