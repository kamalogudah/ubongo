# Generative Adversarial Network (GAN)

**Source:** Isola, P., Zhu, J-Y., Zhou, T., & Efros, A. A. (2017). *Image-to-Image Translation with Conditional Adversarial Networks.* arXiv:1611.07004 [cs.CV].

A generative adversarial network (GAN) is a generative model that learns to produce realistic data by pitting two neural networks against each other. A **generator** learns to create synthetic samples that look like real data, while a **discriminator** learns to distinguish real samples from generated ones. The generator improves by learning to fool the discriminator.

## Basic Objective

The generator $G$ maps a random noise vector $z$ to a sample $G(z)$. The discriminator $D$ outputs a probability that a sample is real. They play a minimax game:

$$\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}}[\log D(x)] + \mathbb{E}_{z \sim p_z}[\log(1 - D(G(z)))]$$

- $D$ tries to maximize $V$ — correctly classify real and fake.
- $G$ tries to minimize $V$ — make $D(G(z))$ close to 1.

## Conditional GANs (cGAN)

In a **conditional GAN**, both generator and discriminator receive additional conditioning information $x$. For image-to-image translation, the input image is the condition:

$$\min_G \max_D \mathcal{L}_{cGAN}(G, D) = \mathbb{E}_{x,y}[\log D(x, y)] + \mathbb{E}_{x,z}[\log(1 - D(x, G(x, z)))]$$

pix2pix is a conditional GAN framework for paired image-to-image translation. The discriminator observes the input image $x$ and either the real target $y$ or the generated output $G(x,z)$, and learns to classify (x,y) pairs as real or fake.

## Key Architectural Choices in pix2pix

| Component | Choice | Purpose |
|---|---|---|
| **Generator** | U-Net with skip connections | Preserve low-level spatial information between input and output |
| **Discriminator** | PatchGAN | Classify local image patches rather than the whole image; encourages sharp, realistic textures |
| **Loss** | cGAN + L1 | Adversarial loss ensures realism; L1 loss encourages pixel-level alignment with ground truth |

## Applications

- Labels → photo (semantic segmentation masks to realistic images)
- Black-and-white → color
- Edges → photo
- Aerial photo → map
- Day → night
- Sketch → portrait

## Training Challenges

- **Mode collapse:** generator produces a small variety of outputs that reliably fool the discriminator.
- **Non-convergence:** the minimax objective can oscillate or diverge.
- **Evaluation difficulty:** no explicit likelihood; quality is often judged by human evaluation or FID.

## Relationship

- GANs are one of the major generative-model families, alongside [[variational-autoencoder|VAEs]], autoregressive models, and [[diffusion-model|diffusion models]].
- Conditional GANs are the basis of [[image-to-image-translation|image-to-image translation]] methods such as pix2pix.
- [[latent-diffusion-model|Stable Diffusion]] and modern image generators largely replaced GANs for high-quality synthesis because diffusion models are more stable and cover more modes, though they are slower.
- The [[convolutional-neural-network|CNN]] is the default backbone for both generator and discriminator in image GANs.
- GANs are an example of implicit generative modeling: they learn to sample from the data distribution without explicitly estimating its density.
