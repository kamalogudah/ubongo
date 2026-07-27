# Vector Embedding

**Sources:** Bergmann, D. & Stryker, C. (2026). *What is Vector Embedding?* IBM Think. | Bergmann, D. (2026). *What Is Latent Space?* IBM Think.

A vector embedding is a numerical representation of a data point — a word, sentence, image, audio clip — as an ordered array of numbers (a vector) such that the mathematical relationships between vectors reflect meaningful real-world relationships between the data points they represent.

> "Vector embeddings are numerical representations of data points that express different types of data, including nonmathematical data such as words or images, as an array of numbers that machine learning models can process." — Bergmann & Stryker, 2026

AI models operate through mathematical logic. Any data fed to a model must be expressed numerically. Vector embedding is the mechanism that bridges unstructured data (text, images, audio) and the numerical operations that power [[machine-learning]].

## What a Vector Is

A vector is a one-dimensional ordered array of numbers: `[0.3, -1.2, 0.7, ...]`. Each element is a **dimension**, corresponding to a feature of the data. A 768-dimensional vector (common for BERT-style embeddings) has 768 features, each encoding some aspect of the data.

More generally, data can be represented as **tensors** — scalars (0D), vectors (1D), matrices (2D), or N-dimensional arrays. Images are naturally 3D tensors (height × width × color channels). Deep learning frameworks like PyTorch operate directly on tensors.

## Similarity Metrics

The core assumption: **similar data points should have similar (nearby) vector embeddings**. Three common distance measures:

| Metric | Measures | Sensitivity |
|---|---|---|
| **Euclidean distance** | Straight-line distance | Sensitive to magnitude |
| **Cosine similarity** | Angle between vectors | Magnitude-invariant (preferred for text) |
| **Dot product** | Un-normalized cosine | Captures both direction and magnitude |

Cosine similarity is standard for NLP because it normalizes for word frequency, which varies across documents.

## Embedding Models

Embedding models are trained to produce vectors that capture meaningful structure:
- **Word2Vec / GloVe:** Shallow neural networks trained on word co-occurrence statistics. Classic word embeddings.
- **[[bert|BERT]]:** Bidirectional encoder trained on [[masked-language-modeling]]. Produces contextual embeddings where the same word gets different vectors in different contexts.
- **CNNs:** Standard architecture for image embeddings, extracting feature maps via convolution.
- **CLIP (OpenAI):** Jointly trained image + text encoders using contrastive learning, enabling cross-modal search.

## Dimensionality and Latent Space

Raw embeddings of complex data (a 28×28 image = 784-dimensional vector) contain many irrelevant dimensions. **[[dimensionality-reduction]]** compresses these down to a lower-dimensional **[[latent-space]]** that retains only semantically meaningful structure.

## Applications

- **[[rag|Retrieval Augmented Generation (RAG)]]:** Semantic search retrieves documents by comparing query embeddings to document embeddings via nearest-neighbor search in a **vector database**. Vectors with high cosine similarity are retrieved as context.
- **Image search / multimodal search:** CLIP-style models map text and images into a shared embedding space.
- **Recommendation systems:** Product embeddings enable "similar items" recommendations.
- **[[latent-space]] navigation:** LLMs manipulate contextual word embeddings through [[self-attention]] to progressively refine their "understanding" of a sequence.

## Relationship

- [[latent-space]] — the high-dimensional space in which embeddings live; nearby embeddings correspond to semantically similar data.
- [[rag]] — vector embeddings enable semantic retrieval; RAG pipelines live and die by embedding quality.
- [[bert]] — the dominant text embedding model; produces contextual embeddings via bidirectional attention.
- [[dimensionality-reduction]] — techniques (PCA, autoencoders) that compress high-dimensional embeddings into efficient latent representations.
- [[self-attention]] — the transformer mechanism that transforms static word embeddings into contextual latent representations.
