# Supervised Learning

**Sources:** Belcic, I. & Stryker, C. (2026). *What Is Supervised Learning?* IBM Think. | Bergmann, D. (2026). *What Are Machine Learning Algorithms?* IBM Think.

Supervised learning is the [[machine-learning]] paradigm where models are trained on **labeled datasets** — input-output pairs in which the correct output (ground truth) is known — to learn the relationship between inputs and outputs.

> "Supervised learning is a machine learning technique that uses labeled data sets to train AI models to identify the underlying patterns and relationships. The goal is to create a model that can predict correct outputs on new real-world data." — Belcic & Stryker, 2026

## Ground Truth and Loss Functions

**Ground truth** is the verified correct answer for any given input, provided by labeled data (or, in self-supervised variants, derived from the data structure itself). Supervised learning is formally defined as **minimizing a loss function** that measures divergence between model predictions and ground truth:

- **Regression:** Minimizes mean squared error (MSE) or similar. Predicts continuous values (price, temperature, duration).
- **Classification:** Minimizes cross-entropy or similar. Predicts discrete categories (spam/not-spam, image class).

The gradient of the loss function with respect to model parameters, computed via **backpropagation**, drives **gradient descent** optimization.

## Self-Supervised Learning

When labeling data at scale is prohibitively expensive, self-supervised learning derives supervisory signals from the structure of unlabeled data:
- [[bert|BERT]] is trained to predict masked tokens from their context ([[masked-language-modeling]]).
- Autoregressive LLMs ([[gpt-3|GPT-3]], etc.) predict the next token given all previous tokens.

Self-supervised learning enables the pre-training of [[foundation-models]] on massive unlabeled corpora.

## Common Algorithms

**Regression:** Linear regression, polynomial regression, decision trees, gradient boosting.

**Classification:** Logistic regression, support vector machines (SVMs), k-nearest neighbor (KNN), Naïve Bayes, random forest, neural networks.

**Key note:** Naïve Bayes uses [[bayesian-statistics|Bayes' theorem]] to model the probability that an input belongs to each class, assuming feature independence.

## The Bias-Variance Problem

Supervised learning faces the fundamental [[bias-variance-tradeoff]]: simple models underfit (high bias), complex models overfit (high variance). **[[data-leakage]]** is a practical failure mode where test information contaminates training, producing falsely optimistic metrics.

## Relationship to Other Paradigms

- Unsupervised learning uses no ground truth; useful for discovering latent structure.
- [[rlhf|Reinforcement learning]] uses a reward signal rather than explicit ground truth labels; used for [[alignment]] of LLMs.
- Semi-supervised learning combines a small labeled set with a large unlabeled set.

## Relationship

- [[machine-learning]] — supervised learning is the dominant ML paradigm for classification and regression.
- [[rlhf]] — LLMs are fine-tuned via a supervised step (SFT) before RL from human feedback.
- [[instructgpt]] — a direct application of supervised fine-tuning followed by RLHF.
- [[bias-variance-tradeoff]] — the core diagnostic framework for supervised model quality.
- [[data-leakage]] — the most common practical failure mode in supervised learning pipelines.
- [[feature-engineering]] — data preparation that feeds into supervised training.
- [[class-imbalance]] — a common data distribution problem in classification tasks that misleads accuracy metrics and requires resampling or loss reweighting.
