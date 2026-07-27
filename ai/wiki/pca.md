# Principal Component Analysis (PCA)

**Sources:** IBM (2026). *What Is Principal Component Analysis?* IBM Think. | Lee, F. (2026). *What Is Singular Value Decomposition (SVD)?* IBM Think.

Principal Component Analysis (PCA) is a [[dimensionality-reduction]] technique that transforms a dataset's original (often correlated) variables into a smaller set of uncorrelated variables called **principal components**, each of which is a linear combination of the originals capturing the directions of maximum variance.

Karl Pearson developed PCA in 1901; it became widely used once computers made multivariate computations tractable.

## How It Works

PCA finds the axes in the original feature space along which data varies the most:

1. **Standardize** the data (zero mean, unit variance for each feature).
2. **Compute the covariance matrix** — a d×d matrix summarizing how each pair of features varies together.
3. **Compute eigenvectors and eigenvalues** of the covariance matrix. Eigenvectors are the principal component *directions*; eigenvalues are the *magnitudes* of variance along each direction.
4. **Rank by eigenvalue** — the eigenvector with the largest eigenvalue is PC1 (explains the most variance); the next is PC2 (must be orthogonal to PC1), and so on.
5. **Project the data** onto the top-k principal components, creating a k-dimensional representation.

The eigenvectors are computed via [[svd|Singular Value Decomposition (SVD)]]: the right singular vectors of the data matrix correspond exactly to the principal components.

## Properties

- **Orthogonality:** Principal components are uncorrelated with each other. Each captures a distinct source of variation.
- **Information preservation:** PCA retains the subset of directions that explain most of the total variance. A scree plot helps choose how many components to keep (elbow method).
- **Linearity:** PCA can only capture linear relationships. Non-linear structure requires non-linear techniques (autoencoders, t-SNE, UMAP).
- **Supervision:** PCA is unsupervised — it ignores class labels. Contrast with [[lda|LDA]], which is supervised and maximizes class separation.

## Use Cases

- **Data visualization:** Project high-dimensional data to 2D/3D for plotting.
- **Preprocessing:** Remove correlated, redundant features before feeding data to ML algorithms.
- **Noise reduction:** Minor principal components often capture noise; discarding them denoises the data.
- **Image compression:** Approximate image matrices with fewer principal components.
- **Genomics, finance, NLP:** Anywhere many correlated features exist.

## PCA vs. LDA

| | PCA | LDA |
|---|---|---|
| **Supervised?** | No | Yes (requires class labels) |
| **Objective** | Maximize variance | Maximize class separation |
| **Use case** | Unsupervised preprocessing | Classification preprocessing |

## Relationship

- [[dimensionality-reduction]] — PCA is the canonical linear dimensionality reduction technique.
- [[svd]] — PCA is implemented via SVD; the singular values of the centered data matrix equal the square roots of the eigenvalues of the covariance matrix.
- [[lda]] — the supervised counterpart to PCA.
- [[latent-space]] — PCA is one mechanism for computing a latent representation of data.
- [[feature-engineering]] — PCA is the most common unsupervised feature extraction technique.
- [[vector-embedding]] — PCA can compress high-dimensional embeddings into more efficient representations.
