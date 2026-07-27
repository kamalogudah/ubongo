# Contrastive Learning

**Source:** Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020.

Contrastive learning is a self-supervised learning technique in which a model learns representations by comparing similar (positive) pairs against dissimilar (negative) pairs. The goal is to pull representations of similar samples closer together in embedding space while pushing representations of dissimilar samples farther apart.

## Basic Idea

Instead of predicting labels or reconstructing inputs, a contrastive model learns to answer the question: *Are these two inputs a match?*

Given:
- A positive pair $(x, x^+)$ — two views of the same underlying example
- Negative pairs $(x, x_i^-)$ — views of different examples

The model learns an encoder $f$ such that:

$$\text{sim}(f(x), f(x^+)) \gg \text{sim}(f(x), f(x_i^-))$$

where $\text{sim}$ is a similarity function such as cosine similarity or dot product.

## CLIP's Contrastive Objective

[[clip|CLIP]] applies contrastive learning across modalities:

- Positive pairs: (image, matching caption)
- Negative pairs: (image, all other captions in the batch)

For a batch of $N$ (image, text) pairs, CLIP maximizes the diagonal terms of the $N \times N$ similarity matrix and minimizes the off-diagonal terms.

## Other Contrastive Methods

| Method | Domain | Key idea |
|---|---|---|
| SimCLR | Vision | Augment the same image twice; treat augmented pairs as positives |
| MoCo | Vision | Use a memory bank or momentum encoder to store negative samples |
| CLIP | Vision-language | Contrast images with their matching captions |

## Why It Works

- Learning from raw co-occurrence data scales beyond manually labeled datasets.
- The model learns semantically meaningful representations because matching pairs share underlying content.
- Negative samples provide a rich training signal: the model must distinguish subtle differences.

## Relationship

- Contrastive learning is a form of [[self-supervised-learning|self-supervised learning]]; it does not require human annotations.
- It is the training objective behind [[clip|CLIP]] and many modern vision and multimodal models.
- It connects to [[zero-shot-learning|zero-shot learning]]: once representations are aligned in a shared space, new concepts can be specified by describing them.
- In [[multimodal-learning|multimodal learning]], contrastive objectives align representations across modalities such as vision and language.
