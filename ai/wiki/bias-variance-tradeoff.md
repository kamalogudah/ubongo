# Bias-Variance Tradeoff

**Source:** Lee, F. (2026). *What is Bias-Variance Tradeoff?* IBM Think.

The bias-variance tradeoff is the fundamental tension in [[supervised-learning]]: reducing one source of prediction error tends to increase the other. Every choice of model architecture, regularization, and training strategy is implicitly navigating this tradeoff.

## Two Sources of Prediction Error

**Bias** measures how far off a model's predictions are *on average* from the ground truth, due to overly simplistic assumptions. A high-bias model **underfits**: it fails to capture the true pattern in the data. High training error AND high test error.

**Variance** measures how much a model's predictions change across different training datasets. A high-variance model **overfits**: it memorizes the training data including its noise, and generalizes poorly. Low training error but high test error.

The total expected prediction error decomposes mathematically as:

```
Total Error = Bias² + Variance + Irreducible Noise
```

The irreducible noise term reflects randomness inherent in the data — it cannot be reduced by any model.

## Illustration: Polynomial Regression

Fitting polynomials of increasing degree to a noisy sinusoidal signal:
- **Degree 1 (straight line):** High bias, low variance. MSE ~0.29. Underfits the curve.
- **Degree 4:** Balanced. MSE ~0.07. Captures the pattern without overfitting noise.
- **Degree 25:** Low bias, high variance. MSE ~0.06 on training set but fails on new data. The curve becomes squiggly, memorizing every noise point.

## Managing the Tradeoff

### Regularization
Adds a penalty term to the loss function that discourages large model weights, constraining complexity:
- **L2 (Ridge):** Penalizes the squared magnitude of weights. Shrinks all weights toward zero. Reduces variance.
- **L1 (LASSO):** Penalizes absolute values of weights. Can zero out irrelevant features entirely, performing implicit [[feature-engineering|feature selection]].

### Ensemble Methods
- **Bagging (e.g., Random Forest):** Trains multiple high-variance models on random data subsets and averages their predictions. Reduces variance without increasing bias.
- **Boosting (e.g., XGBoost, AdaBoost):** Trains models sequentially, each correcting the previous model's errors. Primarily reduces bias.

### Architecture-Specific Strategies
- **Dropout:** Randomly disables neurons during training, forcing redundant representations. Reduces overfitting.
- **Batch normalization:** Stabilizes training, reducing variance.
- **Early stopping:** Halts training when validation loss increases, preventing the model from memorizing noise.
- **Transfer learning:** Pretrained models on large datasets generalize better with fewer parameters to tune.

## Modern Complications: Double Descent

Large overparameterized models (e.g., deep neural networks with more parameters than training samples) sometimes *defy* the classical bias-variance curve: test error initially rises with model complexity, then falls again past a threshold — a phenomenon called **double descent** (Belkin et al., 2019). This partially explains why very large LLMs generalize well despite their enormous capacity.

## Relationship

- [[machine-learning]] — the bias-variance tradeoff governs all [[supervised-learning|supervised]] model design decisions.
- [[scaling-laws]] — one explanation for why scaling up LLMs works: in the double-descent regime, more capacity reduces both bias and effective variance simultaneously.
- [[rlhf]] — regularization principles apply to RLHF fine-tuning; the KL penalty in PPO is essentially a regularization term preventing the policy from drifting too far from the base model.
- [[feature-engineering]] — poor feature selection causes overfitting (too many correlated features) or underfitting (information lost in transformation).
- [[uncertainty-quantification]] — uncertainty estimates are directly related to variance: high-variance models produce high-uncertainty predictions.
