# Variational Autoencoder (VAE)

**Source:** Rombach, R., Blattmann, A., Lorenz, D., Esser, P., & Ommer, B. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models.* arXiv:2112.10752 [cs.CV].

A variational autoencoder (VAE) is a generative model that learns to encode data into a probabilistic latent space and then decode it back. Unlike a standard autoencoder, which learns a deterministic latent representation, a VAE learns a distribution over latent variables, enabling sampling and generation.

## Architecture

A VAE has two parts:

- **Encoder $q_\phi(z|x)$:** maps an input $x$ to a distribution over latent variables $z$, usually a Gaussian with learned mean and variance.
- **Decoder $p_\theta(x|z)$:** maps a latent sample $z$ back to a reconstruction of the input.

## Training Objective

The VAE is trained to maximize the evidence lower bound (ELBO):

$$\mathcal{L}(\theta, \phi; x) = \mathbb{E}_{q_\phi(z|x)}[\log p_\theta(x|z)] - D_{KL}(q_\phi(z|x) \parallel p(z))$$

- **Reconstruction term:** encourages the decoder to accurately reconstruct the input.
- **KL divergence term:** encourages the learned latent distribution to be close to a prior (usually standard normal), making the latent space smooth and structured.

## VAEs in Latent Diffusion Models

[[latent-diffusion-model|Stable Diffusion]] uses a VAE-like autoencoder as its first stage:

1. The encoder compresses an image $x$ into a latent code $z = E(x)$.
2. The diffusion model learns to generate latent codes.
3. The decoder reconstructs images from latent codes: $\tilde{x} = D(z)$.

The autoencoder is trained with a combination of perceptual loss and a patch-based adversarial objective to ensure reconstructions are sharp and realistic, not just pixel-accurate.

## VAE vs. GAN vs. Diffusion

| Model | Strength | Weakness |
|---|---|---|
| **VAE** | Stable training, explicit latent space, good for representation learning | Samples can be blurry |
| **GAN** | Sharp, realistic samples | Mode collapse, unstable training |
| **Diffusion** | High quality, good mode coverage | Slow sampling |

## Relationship

- VAEs are a foundational generative-model family alongside [[generative-adversarial-network|GANs]] and [[diffusion-model|diffusion models]].
- They provide the perceptual compression stage in [[latent-diffusion-model|latent diffusion models]].
- They are related to autoencoders and representation learning.
- Their probabilistic latent space makes them useful for learning structured, continuous representations that can be interpolated and sampled.
