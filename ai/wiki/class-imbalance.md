# Class Imbalance

**Sources:** Murel, J. (2026). *What is downsampling?* IBM Think. | Murel, J. (2026). *What is upsampling?* IBM Think.

Class imbalance occurs when training data has a heavily skewed distribution across classes — one class (the "majority") vastly outnumbers another (the "minority"). This is the norm, not the exception, in real-world classification problems: fraud (~0.1% of transactions), disease diagnosis (rare diseases), spam detection, and fault detection all involve minority classes.

**Why it matters:** A naive classifier that predicts "not fraud" for every transaction achieves 99.9% accuracy — while being completely useless. Standard accuracy metrics are misleading with imbalanced data. Better metrics: precision-recall curves, ROC curves, F1 score, or metrics per class.

## Two Rebalancing Strategies

### Downsampling (Undersampling)
**Removes** samples from the majority class until it matches the minority class size.

- **Pros:** Faster training (smaller dataset); eliminates redundant majority class samples.
- **Cons:** Throws away real data; may discard informative samples.
- **When to use:** Large majority class with abundant examples; minority class is already well-represented.

Common techniques: Random undersampling (random deletion), Tomek links (remove majority points that are close to minority points, clarifying the decision boundary), Edited Nearest Neighbors (remove misclassified majority points).

### Upsampling (Oversampling)
**Adds** synthetic samples to the minority class until it matches the majority class size.

- **Pros:** No data loss; can generalize minority class distribution.
- **Cons:** Risk of overfitting to minority class if synthetic samples aren't diverse.
- **When to use:** Minority class is small but each sample is informative; data collection for minority class is expensive.

**SMOTE (Synthetic Minority Oversampling Technique):** The standard upsampling method. For each minority sample, generates new synthetic samples along the line segments between the sample and its k-nearest minority-class neighbors. Creates plausible new samples rather than just duplicating existing ones.

## Other Approaches

- **Class-weighted loss:** Assign higher loss weight to minority class predictions during training. Doesn't change the data; changes what the model optimizes.
- **Threshold adjustment:** Move the classification threshold (e.g., from 0.5 to 0.2 for fraud detection) to catch more minority class instances at the cost of more false positives.
- **[[synthetic-data|Synthetic data]]:** Use GANs or VAEs to generate realistic minority class samples.

## Signal Processing Disambiguation

In digital signal processing (DSP), "downsampling" (decimation) means reducing the sampling rate of a signal by an integer factor — a different operation. Similarly, image processing uses "downsampling" to mean reducing image resolution. These should not be confused with the data balancing meaning.

## Relationship

- [[machine-learning]] / [[supervised-learning]] — class imbalance affects any classification task; handling it is a prerequisite for meaningful model evaluation.
- [[feature-engineering]] — resampling is part of the data preprocessing pipeline.
- [[synthetic-data]] — upsampling with SMOTE or GAN-based generation are forms of targeted synthetic data creation for minority classes.
- [[bias-variance-tradeoff]] — heavy oversampling can cause overfitting on the minority class (high variance); heavy undersampling can cause underfitting (high bias).
