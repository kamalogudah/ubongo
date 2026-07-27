# Diffusion Model

**Source:** Rombach, R., Blattmann, A., Lorenz, D., Esser, P., & Ommer, B. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models.* arXiv:2112.10752 [cs.CV].

A diffusion model is a generative model that learns to generate data by reversing a gradual noising process. Starting from random noise, the model iteratively denoises samples until they resemble realistic data.

## Forward and Reverse Processes

Diffusion models define two Markov processes:

**Forward process:** gradually add Gaussian noise to a data sample $x_0$ over $T$ steps:

$$q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t I)$$

After enough steps, the data becomes pure noise.

**Reverse process:** train a neural network to reverse the noise addition:

$$p_\theta(x_{t-1} | x_t) = \mathcal{N}(x_{t-1}; \mu_\theta(x_t, t), \Sigma_\theta(x_t, t))$$

At generation time, sample pure noise and run the reverse process to produce data.

## Training Objective

The model is usually trained to predict the noise that was added at each step, or equivalently to predict the original clean sample. A reweighted variational objective is commonly used to improve sample quality.

## Key Properties

| Property | Implication |
|---|---|
| **Likelihood-based** | Good coverage of the data distribution; less mode collapse than GANs |
| **Iterative sampling** | Slower than GANs because many denoising steps are required |
| **Flexible conditioning** | Easy to condition on text, class labels, or other inputs |
| **Stable training** | Does not suffer from the adversarial optimization problems of GANs |

## Diffusion in Latent Space

[[latent-diffusion-model|Latent diffusion models]] such as Stable Diffusion apply diffusion in a compressed latent space rather than pixel space. This reduces computational cost while preserving image quality.

## Applications

- Text-to-image generation (DALL-E, Stable Diffusion)
- Image inpainting and editing
- Super-resolution
- Audio and video generation
- Molecular design

## Relationship

- Diffusion models are one of the major generative-model families, alongside [[generative-adversarial-network|GANs]], [[variational-autoencoder|VAEs]], and autoregressive models.
- They power modern text-to-image systems such as [[latent-diffusion-model|Stable Diffusion]].
- They rely on a U-Net or Transformer backbone to predict noise.
- They are often guided by text embeddings learned by multimodal models such as [[clip|CLIP]].
- In [[ai-agentic-programming|AI agentic programming]], diffusion models can serve as generative tools that agents invoke to create images, diagrams, or other visual assets.
