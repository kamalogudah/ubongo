# Multimodal Learning

**Source:** Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020.

Multimodal learning is the study of machine-learning models that process and relate information from multiple modalities, such as vision, language, audio, and structured data. The goal is to learn representations that capture correspondences across modalities and can be used for tasks that span them.

## Why Multimodality Matters

Human cognition integrates sight, sound, language, and touch. AI systems that can similarly relate multiple modalities can:

- Understand images through natural language descriptions.
- Generate images from text prompts.
- Answer questions about videos.
- Ground language in physical perception.

## The Vision-Language Paradigm

[[clip|CLIP]] is a canonical example of multimodal learning. It trains separate image and text encoders on 400 million (image, text) pairs so that matching images and captions are close in a shared embedding space. This enables:

- Zero-shot image classification via text prompts
- Image retrieval from text queries
- Text-to-image generation guidance (used in DALL-E and Stable Diffusion)

## Common Architectures

| Approach | Description | Example |
|---|---|---|
| **Dual encoders** | Separate encoders for each modality; aligned via contrastive loss | CLIP |
| **Fusion models** | Single model that processes combined multimodal inputs | Visual question answering systems |
| **Encoder-decoder** | One modality encoded, another decoded | Text-to-image diffusion models |

## Training Objectives

- **Contrastive objectives:** align matching pairs across modalities
- **Reconstruction objectives:** reconstruct one modality from another
- **Generative objectives:** generate one modality conditioned on another

## Relationship

- Multimodal learning extends the [[foundation-models|foundation-model]] paradigm beyond a single modality.
- It depends on [[contrastive-learning|contrastive learning]] or other alignment objectives to map different modalities into a shared space.
- It enables [[zero-shot-learning|zero-shot transfer]]: a model trained on image-text pairs can classify images into categories described in language.
- In [[ai-agentic-programming|AI agentic programming]], multimodal agents can perceive visual or audio inputs and act on natural-language instructions.
- [[latent-diffusion-model|Stable Diffusion]] and other text-to-image models are multimodal generative systems: they generate images conditioned on text embeddings.
