# Linear Discriminant Analysis (LDA)

**Sources:** IBM (2026). *What Is Linear Discriminant Analysis?* IBM Think. | Murel, J. (2026). *What is Feature Engineering?* IBM Think.

Linear Discriminant Analysis (LDA) is a supervised [[dimensionality-reduction]] technique that projects data from a high-dimensional space onto a lower-dimensional space by finding the linear combination of features that **maximizes class separation** — the distance between class means — while **minimizing within-class variance**.

LDA differs from [[pca|PCA]] in a critical way: PCA ignores class labels and maximizes overall variance; LDA exploits class labels to maximize the *discriminative* structure that separates classes.

## The Fisher Criterion

Developed from Sir Ronald Fisher's 1930s linear discriminant, LDA follows the Fisher criterion:
- **Maximize:** Distance between the projected class means (between-class scatter).
- **Minimize:** Variance within each class (within-class scatter).

This yields a projection that is most useful for classification — the classes are as far apart as possible after projection.

## How LDA Works

1. Compute the **within-class scatter matrix** (how samples within each class are distributed).
2. Compute the **between-class scatter matrix** (how class centroids are separated).
3. Find **eigenvectors** of the within-class scatter matrix inverted and multiplied by the between-class scatter matrix.
4. Project data onto the top-k eigenvectors (discriminants), producing a k-dimensional representation where k ≤ n_classes − 1.

Computationally, LDA uses eigenvalue decomposition, similar to [[pca|PCA]] (and ultimately [[svd|SVD]]).

## Key Assumptions

- Input data follows a **Gaussian distribution** in each class.
- Data is **linearly separable** (a straight hyperplane can separate the classes).
- All classes share the **same covariance matrix** (homoscedasticity).

These assumptions limit LDA in high-dimensional spaces and when class distributions overlap significantly. Alternatives: kernel LDA (non-linear), Quadratic Discriminant Analysis (relaxes equal covariance assumption).

## LDA vs. PCA

| | LDA | PCA |
|---|---|---|
| **Supervised?** | Yes (requires class labels) | No |
| **Objective** | Maximize class separation | Maximize variance |
| **Suitable for** | Classification preprocessing | General dimensionality reduction |
| **Output dimensions** | At most n_classes − 1 | Up to n_features |

## Classification via Bayes

LDA is a **generative classifier**: it models the data distribution for each class using the Gaussian parameters (mean vector, covariance matrix), then applies [[bayesian-statistics|Bayes' theorem]] to classify new points:

$$P(\text{class} \mid x) \propto P(x \mid \text{class}) \cdot P(\text{class})$$

This makes LDA both a dimensionality reduction technique and a classification algorithm.

## Relationship

- [[dimensionality-reduction]] — LDA is the supervised alternative to PCA for classification-focused dimensionality reduction.
- [[pca]] — the unsupervised counterpart; different objective (variance vs. class separation).
- [[svd]] — LDA uses eigendecomposition, sharing mathematical structure with SVD.
- [[bayesian-statistics]] — LDA classifies via Bayes' theorem applied to class-conditional Gaussian distributions.
- [[feature-engineering]] — LDA is used as a feature extraction step to improve downstream classifier performance.
