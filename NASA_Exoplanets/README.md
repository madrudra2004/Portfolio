<p align="center">
  <img src="../assets/DS601_Is_It_a_Planet_or_Not.png" alt="Project Banner" width="100%">
</p>

# Is It a Planet or Not? Classifying Kepler Exoplanets with Statistical Learning
> Out of thousands of signals from the Kepler telescope, which ones are real planets?

**Team:** Jiang Minglan · **Madhurima Subramaniam Rudra** · Nehantha Sathesh · Nicolyne Tiana Lie

**Group repository:** [Is-it-a-planet-or-not](https://github.com/mljiang2026-oss/smu-ds601-group-project)

**Tech stack:** Python, pandas, NumPy, scikit-learn, statsmodels, matplotlib, seaborn, SciPy, Jupyter, Git/GitHub

---

## Project Context

_This project was completed as part of DS601: Statistical Learning (SMU) in a group of 4 students._

When a planet passes in front of its star, the star dims slightly. But many other things can cause the same dip, such as two stars orbiting each other. The NASA Kepler mission flagged thousands of these signals as *Kepler Objects of Interest* (KOIs), and each one has to be sorted into a confirmed planet or a false positive.

We asked: **How do Logistic Regression, Gaussian Naive Bayes, and Linear Discriminant Analysis compare at this task, and how much does the decision threshold change the trade-off between missed planets and false alarms?**

## Results at a Glance

| Model | CV ROC AUC | CV PR AUC |
|---|---|---|
| **Logistic Regression** (selected) | **0.971** | **0.944** |
| Gaussian Naive Bayes | 0.959 | 0.921 |
| LDA | 0.948 | 0.910 |

We chose Logistic Regression on **PR AUC** because confirmed planets are the smaller class, and PR AUC reflects performance on that class better than ROC AUC does.

On the held-out test set, the model scored **ROC AUC 0.967** and **PR AUC 0.950**, which means it performed about as well on unseen data as it did in cross-validation.

## The Threshold Trade-off

A classifier outputs a probability for each object. The **threshold** is the cut-off that turns that probability into a label. The default is 0.5, but we found a better operating point at **0.320**.

- **Sensitivity** = TP / (TP + FN): the share of real planets we catch.
- **Specificity** = TN / (TN + FP): the share of false positives we correctly reject.

| Threshold | False negatives (missed planets) | False positives (wrong alarms) |
|---|---|---|
| 0.500 (default) | 243 | 293 |
| **0.320 (chosen)** | **106** | 474 |

Lowering the threshold to 0.320 recovers **137 more confirmed planets** at the cost of **181 extra false positives** that would need follow-up. For a discovery pipeline where missing a planet is costly, that trade is usually worth it. Final cross-validated sensitivity was 0.951, and specificity was 0.878.

## My Contributions

- 1. **Model selection:** Chose **Logistic Regression** as the final model using **PR AUC** as the primary metric, since confirmed planets are the smaller class. Justified the choice with the cross-validated ROC AUC and PR AUC comparison across the three classifiers.
- 2. **Threshold analysis:** Set the decision threshold using a target sensitivity of 95%, following the Kepler team's approach, rather than estimating a cost ratio we had no data for. Selected 0.320 as the operating point (cross-validated sensitivity 0.951, specificity 0.878) and quantified the trade-off: 137 fewer missed planets for 181 more false positives compared with the default 0.5.
- 3. **Held-out test set evaluation:** Prepared the test set so it mirrored training exactly. Dropped the same columns, imputed with training medians, and scaled with training statistics, so no test information leaked into the model. Applied the fixed 0.320 threshold once, without tuning it on test results. Reported test PR AUC 0.949 and sensitivity 0.9404, close to the cross-validation results.
- 4. **Final model deployment:** Refitted the selected specification on all 7,587 labelled KOIs with 20 features and threshold 0.32. Interpreted the standardised coefficients, identifying koi_max_mult_ev as the strongest signal toward false positives (−6.04) and koi_count as the strongest toward confirmed planets (+1.04).

## What I Learned
- :question: **The "right" threshold depends on who you're serving.** Sensitivity and specificity trade off against each other, so the same model can look like a winner or a loser depending on whether the audience cares more about missed planets or wasted follow-up. With no cost data, targeting a sensitivity level is a defensible way to decide.
- :jigsaw: **Coefficients show association, not cause.** A large coefficient tells you what the model uses to tell planets from false positives. It does not tell you what makes a planet real. Standardising the predictors made them comparable, but that comparison still stops at association.
- :zap: **Good test results are a good sign, not proof.** Test sensitivity came in at 0.9404, just under the 0.95 target. I left the threshold alone rather than tuning it on test data, because reporting an honest miss beats quietly hitting the target.
