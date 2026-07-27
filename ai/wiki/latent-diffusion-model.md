# Latent Diffusion Model

**Source:** Rombach, R., Blattmann, A., Lorenz, D., Esser, P., & Ommer, B. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models.* arXiv:2112.10752 [cs.CV].

A latent diffusion model (LDM) is a diffusion model that operates in a compressed latent space rather than directly in pixel space. It was introduced by Stable Diffusion and made high-quality image synthesis feasible on limited computational resources.

## Motivation: Pixel Space Is Wasteful

[[diffusion-model|Diffusion models]] in pixel space are computationally expensive because they must repeatedly evaluate a large neural network on full-resolution RGB images. Much of an image's pixel data corresponds to imperceptible high-frequency details, so the model wastes capacity computing gradients over noise that humans cannot see.

Latent diffusion models solve this by splitting the problem into two stages:

1. **Perceptual compression:** Train an autoencoder that maps images into a lower-dimensional latent space that is perceptually equivalent to the image space.
2. **Generative modeling:** Train a diffusion model in the latent space to learn the semantic and conceptual composition of the data.

## Architecture

| Stage | Model | Role |
|---|---|---|
| **Autoencoder** | VAE or VQGAN | Compress images to latent codes and reconstruct them |
| **Diffusion model** | U-Net with cross-attention | Denoise latent representations iteratively |
| **Conditioning** | Text encoder (e.g., CLIP) | Inject text, class labels, or bounding boxes via cross-attention |

The autoencoder is trained once and reused. The diffusion model learns to reverse a noising process in the latent space. Text or other conditioning is injected through cross-attention layers.

## Stable Diffusion

Stable Diffusion is the best-known latent diffusion model. It operates at a downsampling factor of $f=4$ or $f=8$, meaning a 512×512 image is represented by a 64×64 or 32×32 latent tensor. This greatly reduces memory and compute requirements compared to pixel-space diffusion.

## Conditioning Mechanisms

- **Text-to-image:** text embeddings from CLIP or a dedicated text encoder are fed into cross-attention layers.
- **Class-conditional:** class labels guide generation.
- **Layout-to-image:** bounding boxes or segmentation maps condition the model.
- **Image-to-image:** an existing latent code is partially noised and then denoised toward a new target.

## Impact

LDMs made high-resolution text-to-image generation accessible. They achieve competitive quality with pixel-space diffusion while using far less compute, and they can be run on consumer GPUs.

## Relationship

- LDMs are a type of [[diffusion-model|diffusion model]] that uses a learned latent space.
- They rely on [[variational-autoencoder|VAEs]] or VQGANs for perceptual compression.
- They use a U-Net backbone, a CNN architecture also common in [[generative-adversarial-network|GANs]] and image segmentation.
- They are multimodal: text embeddings condition image generation via cross-attention.
- They contrast with [[generative-adversarial-network|GANs]]: GANs sample in one forward pass but can suffer from mode collapse; diffusion models are slower but more stable and mode-covering.
- Stable Diffusion is a [[foundation-models|foundation model]] for image generation, fine-tuned and adapted for many downstream tasks.
