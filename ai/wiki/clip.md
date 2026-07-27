# CLIP

**Source:** Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020.

CLIP (Contrastive Language-Image Pre-training) is a multimodal model trained to connect images and text. It consists of two encoders — one for images and one for text — trained jointly on 400 million (image, text) pairs collected from the internet. The training objective is simple: given a batch of images and captions, predict which caption goes with which image.

## Architecture

| Component | Input | Output |
|---|---|---|
| **Image encoder** | Image | Fixed-size image embedding |
| **Text encoder** | Caption | Fixed-size text embedding |

Both encoders are based on the [[transformer|Transformer]] architecture. The image encoder can be a Vision Transformer (ViT) or a ResNet; the text encoder is a Transformer.

## Contrastive Pre-training

For each training batch of $N$ (image, text) pairs, CLIP constructs an $N \times N$ similarity matrix by computing the dot product between every image embedding and every text embedding. The model is trained to maximize the similarity of the $N$ correct pairs and minimize the similarity of the $N^2 - N$ incorrect pairs.

This is a [[contrastive-learning|contrastive learning]] objective: the model learns a shared embedding space where matching images and texts are close together and non-matching pairs are far apart.

## Zero-Shot Transfer

At test time, CLIP can classify images without any task-specific training:

1. Embed the names or descriptions of the target classes using the text encoder (e.g., "a photo of a dog").
2. Embed the query image using the image encoder.
3. Predict the class whose text embedding is most similar to the image embedding.

CLIP matched the accuracy of the original ResNet-50 on ImageNet **without using any of the 1.28 million ImageNet training labels**.

## Performance

CLIP transfers non-trivially to over 30 computer vision datasets spanning OCR, action recognition, geo-localization, and fine-grained object classification. It is often competitive with fully supervised baselines despite receiving no task-specific training.

## Limitations

- Performance on fine-grained and abstract tasks lags behind supervised specialists.
- Can inherit biases from web-scraped image-text pairs.
- Requires prompt engineering to describe classes effectively.
- Struggles with tasks that are hard to phrase as image-text similarity.

## Relationship

- CLIP is a [[foundation-models|foundation model]] for vision-language tasks.
- It is a landmark application of [[contrastive-learning|contrastive learning]] and [[multimodal-learning|multimodal learning]].
- It enables [[zero-shot-learning|zero-shot learning]] in computer vision through natural language.
- It influenced later models such as DALL-E and [[latent-diffusion-model|Stable Diffusion]], which use CLIP embeddings to guide text-to-image generation.
- In [[ai-agentic-programming|AI agentic programming]], CLIP-style vision encoders allow agents to perceive and reason about visual input using natural language.
