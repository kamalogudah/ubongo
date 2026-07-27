# Machine Learning

**Sources:** Bergmann, D. (2026). *What is Machine Learning?* IBM Think. | China, C.R. (2026). *Types of Machine Learning.* IBM Think. | Bergmann, D. (2026). *What Are Machine Learning Algorithms?* IBM Think.

Machine learning is the subset of [[artificial-intelligence]] (AI) where algorithms "learn" the patterns of training data and apply that pattern recognition to make accurate predictions on new, unseen data — without explicit, hard-coded rules for every decision.

The central premise: if you optimize a model's performance on tasks that adequately resemble real-world problems, the trained model will generalize to new data. **Generalization** — not just fitting the training set — is the fundamental goal.

## ML vs. Rules-Based AI

Rules-based AI requires a human to manually encode every decision criterion. Machine learning requires only: (1) an appropriate algorithm, and (2) an adequate dataset. The model learns the criteria implicitly from the data. This makes ML more flexible and scalable than rule engineering, especially as task complexity grows.

## Learning Paradigms

All ML algorithms fall into one of three paradigms:

| Paradigm | Ground Truth | Objective |
|---|---|---|
| **[[supervised-learning\|Supervised]]** | Labeled data (ground truth provided) | Minimize loss relative to labels |
| **Unsupervised** | None (unlabeled data) | Discover intrinsic patterns, clusters, structure |
| **Reinforcement** | Reward signal (from environment) | Maximize cumulative reward |

**Semi-supervised** combines labeled and unlabeled data. **Self-supervised** derives supervisory signals from the structure of unlabeled data itself (e.g., masked language modeling in [[bert]]).

End-to-end training often combines paradigms: LLMs undergo self-supervised pre-training, then supervised fine-tuning, then [[rlhf|RL from human feedback]].

## How Models Learn

A model is a mathematical function with adjustable **parameters** (weights). Training iteratively adjusts these parameters to minimize a **loss function** that measures prediction error against the ground truth. Most neural network training uses variants of **gradient descent** — computing the derivative of the loss with respect to each parameter and stepping in the direction that reduces loss.

Data points must be expressed numerically. The process of converting raw data into a usable numerical format is [[feature-engineering]]. Deep learning automates much of this by learning features directly from raw inputs.

## Deep Learning

Deep learning uses multi-layer artificial neural networks ("deep" = many layers). Each layer applies a nonlinear transformation, enabling the network to model arbitrarily complex patterns. Deep learning requires large data and compute but avoids most manual feature engineering. Neural networks are **universal approximators**: for any function, there exists a network that can approximate it.

Key architectures: CNNs (spatial data / images), RNNs (sequences), [[transformer|Transformers]] (sequences via attention, now dominant).

## Key Failure Modes

- **Overfitting:** Model memorizes training data including noise; fails to generalize. Addressed by regularization, dropout, more data.
- **Underfitting:** Model too simple to capture true patterns. Addressed by increasing capacity or improving features.
- **[[data-leakage]]:** Test-set information leaks into training, producing artificially inflated metrics.
- **[[bias-variance-tradeoff]]:** Fundamental tension between these two failure modes.

## Relationship

- [[supervised-learning]] and [[rlhf]] are the specific paradigms powering most modern LLMs.
- [[feature-engineering]] and [[dimensionality-reduction]] are the data preprocessing pipeline that feeds ML algorithms.
- [[latent-space]] is what deep learning models encode during training — the compressed, structured representation of patterns in data.
- [[scaling-laws]] describe how ML performance changes with model size, data, and compute.
- [[foundation-models]] are large ML models trained on broad data, then adapted to many tasks.
