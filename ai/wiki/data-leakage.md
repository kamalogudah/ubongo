# Data Leakage

**Source:** Mucci, T. (2026). *What is Data Leakage in Machine Learning?* IBM Think.

Data leakage occurs when a [[machine-learning]] model uses information during training that **would not be available at prediction time**. The result: the model appears highly accurate during evaluation, then performs poorly in production.

> "Data leakage in machine learning occurs when a model uses information during training that wouldn't be available at the time of prediction." — Mucci, 2026

Leakage is a silent failure mode — the model's metrics look good until deployment reveals the deception. A National Library of Medicine study found that 294 scientific papers across 17 fields were affected by data leakage.

## Two Types

### Target Leakage
A feature used in training reveals the outcome it's supposed to predict. Example: including a "chargeback received" column when training a fraud detector. Chargebacks happen *after* fraud is detected, so this information isn't available at prediction time. The model learns a perfect rule (chargeback → fraud) that cannot apply in the real world.

### Train-Test Contamination
Information from the test set leaks into training through improper preprocessing. Example: applying feature scaling (e.g., standardization) to the entire dataset *before* splitting into train/test. The scaler's mean and variance are computed on all data including test points — so the model indirectly "sees" the test distribution during training.

**Rule:** Any preprocessing step (scaling, imputation, PCA, feature selection) must be *fit only on the training set* and then *applied to the test set* using the training-derived parameters.

## Common Causes

- **Inclusion of future information:** Features that are temporally downstream of the target.
- **Inappropriate feature selection:** Features that are proxies for the target through paths that won't exist at inference.
- **Incorrect cross-validation:** For time-series data, future data points are included in "past" training folds.
- **External data contamination:** Merged datasets that contain information correlated with the target.
- **Re-splitting after tuning:** Iteratively adjusting the model then re-evaluating on the same "test" set.

## Red Flags

- Suspiciously high accuracy (e.g., >99% on a hard task).
- Large gap between training and test performance (may indicate *contamination* rather than ordinary overfitting).
- Model relies heavily on features that are logically irrelevant or available only post-hoc.

## Prevention

- Split data *before* any preprocessing; fit preprocessing only on the training set.
- Use **pipelines** (e.g., scikit-learn `Pipeline`) that automate correct train/test transformations.
- For time-series: split **chronologically**, not randomly.
- Maintain a **held-out test set** that is never touched until final evaluation.
- Have domain experts review feature semantics for temporal and causal validity.

## Relationship

- [[machine-learning]] — data leakage undermines the core goal of generalization; it produces models that optimize for the wrong signal.
- [[supervised-learning]] — the train/test split paradigm is where leakage most commonly occurs.
- [[bias-variance-tradeoff]] — leakage inflates apparent performance, masking the true bias and variance of the model.
- [[feature-engineering]] — many leakage bugs are introduced during feature engineering (scaling, imputation, encoding applied globally instead of per-split).
