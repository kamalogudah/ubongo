# Singular Value Decomposition (SVD)

**Source:** Lee, F. (2026). *What Is Singular Value Decomposition (SVD)?* IBM Think.

Singular Value Decomposition (SVD) is a matrix factorization that decomposes any matrix A into three simpler matrices:

$$A = U \Sigma V^T$$

where U and V are **orthogonal matrices** (columns are perpendicular unit vectors) and Σ is a **diagonal matrix** of **singular values** arranged in descending order. SVD is the foundational tool underlying [[pca|PCA]], recommender systems, and model compression in large neural networks.

## What the Three Matrices Represent

Applied to a matrix where rows = users and columns = movies (a rating matrix):

- **U (left singular vectors):** Each column is a "preference direction" across users. Orthogonality ensures each direction captures a distinct, independent pattern (e.g., "action preference" independent of "romance preference").
- **Σ (singular values):** The diagonal entries measure how *strong* each pattern is. Large singular values → that pattern explains a lot of variance. Small singular values → mostly noise.
- **Vᵀ (right singular vectors):** Each row describes how movies relate to the latent themes discovered by U.

By **retaining only the top-k singular values** (and zeroing out the rest), SVD produces the best rank-k approximation of the original matrix — discarding noise while preserving dominant structure.

## Relationship to Eigenvalues and PCA

Eigenvectors of a matrix are the special directions along which the matrix acts only by scaling (not rotating). SVD generalizes this: every matrix — not just square symmetric ones — can be decomposed into input directions (V), output directions (U), and scaling factors (Σ).

[[pca|PCA]] is implemented via SVD: the right singular vectors V correspond to principal component directions; the squared singular values Σ² correspond to eigenvalues of the covariance matrix.

## Why It Matters for AI

**Low-rank approximation:** Most real-world data matrices have far fewer meaningful patterns than dimensions. SVD isolates the k most important patterns, enabling:
- **Compression:** Store a large matrix as three small ones.
- **Denoising:** Minor singular values capture noise; dropping them cleans the signal.
- **Speed:** Low-rank approximations require far less computation.

**LoRA (Low-Rank Adaptation):** Modern fine-tuning of LLMs (e.g., for [[rlhf|RLHF]]) often uses LoRA, which constrains weight updates to low-rank matrices — a direct application of SVD's insight that most meaningful variation lives in a low-dimensional subspace.

**Recommender systems:** The Netflix Prize-era breakthrough was latent factor models based on SVD, discovering "latent themes" (genres, moods) without ever naming them explicitly.

**[[latent-space]] modeling:** SVD is one mathematical mechanism for encoding [[latent-space|latent spaces]] — the compressed representations that capture the essential structure of high-dimensional data.

## Relationship

- [[pca]] — SVD is the computational backbone of PCA; they are two views of the same matrix decomposition.
- [[dimensionality-reduction]] — SVD is the general-purpose tool underlying most linear dimensionality reduction.
- [[latent-space]] — SVD reveals latent factors, the unobservable dimensions that explain observable variation.
- [[rlhf]] — LoRA fine-tuning (used in RLHF) exploits the low-rank structure of weight updates, grounded in SVD intuitions.
- [[vector-embedding]] — SVD produces compact embeddings by projecting data into the top-k singular vector directions.
