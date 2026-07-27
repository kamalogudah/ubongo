# Uncertainty Quantification

**Sources:** Noble, J. (2026). *Uncertainty Quantification.* IBM Think. | Noble, J. (2026). *What are Bayesian statistics?* IBM Think.

Uncertainty quantification (UQ) is the practice of measuring how confident a model is in its predictions — turning the vague statement "this model might be wrong" into specific, measurable information about how wrong it might be and in what directions.

> "All models are wrong, but some are useful." — George Box (quoted in Noble, 2026)

## Two Types of Uncertainty

- **Aleatoric uncertainty:** Irreducible randomness inherent in the data itself. A weather prediction will never be perfectly certain because weather is genuinely stochastic.
- **Epistemic uncertainty:** Uncertainty due to insufficient knowledge or data. In principle, reducible by collecting more data or improving the model.

Well-calibrated models distinguish these: an ideal system communicates when it's uncertain, rather than outputting a confident prediction that turns out wrong.

## Why It Matters

UQ is important across all ML applications, but critical in high-stakes domains:
- **Medicine:** A 95% confidence in a cancer diagnosis has different implications than a 55% confidence.
- **Engineering:** Safety-critical systems must know when to defer to human judgment.
- **Finance:** Risk management requires not just point forecasts but distributions of outcomes.
- **LLMs:** Models that "hallucinate" confidently are epistemically miscalibrated.

## Methods

### Sampling-Based Methods
- **Monte Carlo simulation:** Run thousands of model passes with varied inputs to characterize the output distribution.
- **Monte Carlo Dropout:** Keep dropout active at inference time and run multiple forward passes. The variance across passes estimates model uncertainty. Computationally efficient; no architectural changes needed.
- **Deep ensembles:** Train multiple independent models with different initializations. Disagreement among ensemble members signals uncertainty.

### Bayesian Methods
[[bayesian-statistics|Bayesian]] approaches treat model parameters as probability distributions rather than fixed values:
- **Gaussian Process Regression:** Provides a distribution over functions; uncertainty estimates are inherent to the output.
- **Bayesian Neural Networks (BNNs):** Model weights as distributions. Computationally expensive but principled.
- **MCMC:** Samples from the posterior distribution over model parameters.

### Conformal Prediction
A distribution-free framework that produces **prediction intervals with guaranteed coverage** — e.g., "the true value falls in this interval 95% of the time." Works for any pre-trained model (black-box). Requires only that data points be exchangeable.

## Calibration Metrics

A model is **calibrated** when its expressed confidence matches its actual accuracy: when it says 90% confident, it should be right ~90% of the time.

- **Expected Calibration Error (ECE):** Average difference between confidence and accuracy, binned by confidence level.
- **Negative Log Likelihood (NLL):** Penalizes confident wrong predictions more heavily than uncertain wrong ones.
- **Brier Score:** Bounded [0,1] measure of probabilistic forecast accuracy.

Modern LLMs are often miscalibrated — overconfident about factual claims they hallucinate.

## Relationship

- [[bayesian-statistics]] — the principled theoretical framework for UQ; Bayesian posteriors are uncertainty distributions.
- [[bias-variance-tradeoff]] — variance (uncertainty in model predictions across different training datasets) is directly related to uncertainty; high-variance models produce uncertain predictions.
- [[machine-learning]] — UQ applies across all ML paradigms; particularly important for deployed models making decisions.
- [[rlhf]] — uncertainty estimates can guide active learning (labeling the most uncertain examples first), improving RLHF efficiency.
- [[guardrails]] — uncertainty-aware guardrails can route low-confidence predictions to human review rather than acting autonomously.
