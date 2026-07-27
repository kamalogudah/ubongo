# Dimensionality Reduction

**Sources:** Bergmann, D. (2026). *What Are Machine Learning Algorithms?* IBM Think. | Bergmann, D. (2026). *What Is Latent Space?* IBM Think. | IBM (2026). *What Is Principal Component Analysis?* IBM Think.

Dimensionality reduction is the process of compressing high-dimensional data into a lower-dimensional representation that **preserves the most meaningful structure** while discarding irrelevant or redundant information.

In machine learning, data often has far more dimensions than needed. A 28×28 grayscale image has 784 pixel dimensions, but most of those pixels are background. Reducing to the essential dimensions that encode actual content (the **[[latent-space]]**) improves model efficiency, reduces overfitting, and enables visualization of otherwise incomprehensible data.

## Why Dimensions Are a Problem

The **curse of dimensionality**: as the number of features grows, data points become increasingly sparse in the feature space, making pattern-finding harder. Adding features beyond a certain point actively degrades model performance. Dimensionality reduction counteracts this.

High-dimensional embeddings also create computational costs: distance calculations across thousands of dimensions are expensive for real-time retrieval (e.g., in [[rag|RAG]] pipelines using [[vector-embedding|vector databases]]).

## Linear Methods

### [[pca|Principal Component Analysis (PCA)]]
Finds the directions of **maximum variance** in the data (principal components) and projects data onto the top-k components. The result is a set of uncorrelated variables that together explain most of the original variance. PCA is unsupervised and linear.

### [[lda|Linear Discriminant Analysis (LDA)]]
Like PCA but **supervised**: uses class labels to find the projection that maximizes class separation rather than overall variance. Suitable for classification preprocessing.

### [[svd|Singular Value Decomposition (SVD)]]
Factorizes any matrix A into U Σ Vᵀ. The singular values in Σ rank the importance of each dimension. Truncating to the top-k singular values produces the best rank-k approximation of the original matrix. PCA is computationally implemented via SVD.

## Non-Linear Methods

### Autoencoders
Neural networks with an encoder-decoder structure. The encoder compresses input data through a bottleneck; the decoder reconstructs it. Trained to minimize **reconstruction loss**, the encoder learns to extract only the most salient features. Unlike PCA, autoencoders can model **non-linear** relationships between features.

Variational Autoencoders (VAEs) encode data as a probability distribution rather than a point, enabling generative tasks: new samples can be synthesized by sampling from the learned distribution.

### t-SNE
t-Distributed Stochastic Neighbor Embedding: maps high-dimensional data to 2D or 3D for visualization, preserving local neighborhood structure. Computationally expensive; used only for visualization, not for training.

## In the Context of This Wiki

Dimensionality reduction is the technical operation that underlies [[latent-space]] encoding. When Fernandez (2024) describes the latent space as "a compressed representation of knowledge in model weights," the compression is achieved by the dimensionality reduction implicit in every layer of a neural network.

## Relationship

- [[latent-space]] — dimensionality reduction is *how* latent space is encoded: the low-dimensional representation that retains structure.
- [[pca]] — the most widely used linear dimensionality reduction technique.
- [[svd]] — the linear algebra foundation that makes PCA computationally tractable.
- [[vector-embedding]] — embeddings often require dimensionality reduction to become efficient.
- [[feature-engineering]] — dimensionality reduction is a key step in the feature engineering pipeline.
