# Bayesian Statistics

**Sources:** Noble, J. (2026). *What are Bayesian statistics?* IBM Think. | Noble, J. (2026). *Uncertainty Quantification.* IBM Think.

Bayesian statistics is an approach to statistical inference grounded in **Bayes' theorem**: the probability of a hypothesis should be updated in light of new evidence. Rather than producing a single point estimate, Bayesian methods produce **probability distributions** over unknowns — making uncertainty an explicit, first-class quantity.

## Bayes' Theorem

$$p(\theta \mid D) = \frac{p(D \mid \theta) \cdot p(\theta)}{p(D)}$$

- **Prior** $p(\theta)$: Belief about the hypothesis *before* seeing the data.
- **Likelihood** $p(D \mid \theta)$: Probability of observing the data given the hypothesis.
- **Evidence** $p(D)$: Marginal likelihood — how probable the observed data is overall.
- **Posterior** $p(\theta \mid D)$: Updated belief *after* incorporating the data.

The posterior is the central output. It can be used to compute point estimates (mean, mode), credible intervals, and predictive distributions for new data.

## Bayesian vs. Frequentist Statistics

| | Frequentist | Bayesian |
|---|---|---|
| **Parameters** | Fixed but unknown constants | Random variables with distributions |
| **Output** | Point estimates + confidence intervals | Full posterior distributions |
| **Uncertainty** | Indirect (standard errors, p-values) | Intrinsic to the distribution |
| **Prior knowledge** | Not incorporated | Explicit priors encode prior beliefs |

A p-value answers: "How surprising would this data be if the null hypothesis were true?" A **Bayes factor** directly compares two hypotheses: "How much more likely is hypothesis H₁ vs. H₀ given the data?"

## In Machine Learning

Bayesian reasoning underlies several ML techniques:

- **Naïve Bayes classifier:** Applies Bayes' theorem to classification. For each class, models the probability of observing each feature. Assumes feature independence (the "naïve" part). Fast and effective for text classification and spam detection.
- **[[lda|Linear Discriminant Analysis]]:** Uses Bayesian reasoning to classify new points given modeled class distributions.
- **Gaussian Process Regression:** A fully Bayesian approach to regression that provides a distribution over functions, enabling calibrated uncertainty estimates.
- **Bayesian neural networks:** Treat network weights as probability distributions rather than fixed values, enabling principled [[uncertainty-quantification]].
- **[[rlhf|RLHF]] and reward modeling:** Bayesian reasoning underpins approaches to modeling human preference distributions from limited feedback.

## Priors: A Source of Confusion

Priors encode subjective beliefs — but they are not arbitrary. Priors can be:
- **Informative:** Based on prior research or domain knowledge.
- **Uninformative (flat):** Uniform distributions that let the data dominate.
- **Conjugate:** Chosen such that the posterior has the same distributional family as the prior (e.g., Beta prior for Bernoulli likelihoods), enabling closed-form solutions without MCMC.

When data is abundant, the posterior converges toward the same result as frequentist estimation regardless of prior. Priors matter most when data is scarce — precisely when incorporating prior knowledge is most valuable.

## Computational Methods

For most real-world models, the posterior cannot be computed analytically:
- **MCMC (Markov Chain Monte Carlo):** Samples from the posterior distribution. Metropolis-Hastings and Hamiltonian Monte Carlo are common algorithms.
- **Variational Inference:** Approximates the posterior with a simpler distribution (often Gaussian) via optimization.
- **Laplace Approximation:** Fits a Gaussian around the mode of the posterior.

## Relationship

- [[uncertainty-quantification]] — Bayesian methods are the principled framework for quantifying model uncertainty; Bayesian posteriors *are* uncertainty distributions.
- [[machine-learning]] — statistical machine learning is built on Bayesian and frequentist reasoning; logistic regression, Naïve Bayes, and regularization all have Bayesian interpretations.
- [[lda]] — uses Bayes' theorem to classify data points given learned class distributions.
- [[rlhf]] — reward modeling can be framed as Bayesian inference over human preferences.
