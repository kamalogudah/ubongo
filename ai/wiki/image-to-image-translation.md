# Image-to-Image Translation

**Source:** Isola, P., Zhu, J-Y., Zhou, T., & Efros, A. A. (2017). *Image-to-Image Translation with Conditional Adversarial Networks.* arXiv:1611.07004 [cs.CV].

Image-to-image translation is the task of transforming an image from one representation or domain into another while preserving the underlying scene structure. Examples include converting segmentation labels into photorealistic images, colorizing black-and-white photos, turning edges into photographs, or converting aerial photos into maps.

## Core Insight

Traditionally, each image-to-image task was solved with a separate hand-engineered algorithm and loss function. pix2pix showed that the same conditional GAN architecture and objective can solve many such tasks with only changes to the training data.

> "These problems are often treated with application-specific algorithms, even though the setting is always the same: map pixels to pixels." — Isola et al., 2017

## Paired vs. Unpaired Translation

| Type | Training data | Example methods |
|---|---|---|
| **Paired** | Input-output pairs aligned pixel-wise | pix2pix |
| **Unpaired** | Separate sets of images from each domain, no correspondences | CycleGAN, UNIT |

pix2pix requires paired training data; CycleGAN later relaxed this requirement.

## The pix2pix Pipeline

1. **Input:** an image in the source domain (e.g., edge map)
2. **Generator (U-Net):** produces an output image in the target domain (e.g., photo)
3. **Discriminator (PatchGAN):** judges whether local patches of the output are realistic and consistent with the input
4. **Loss:** combined adversarial loss + L1 reconstruction loss

## Loss Function

$$G^* = \arg \min_G \max_D \mathcal{L}_{cGAN}(G, D) + \lambda \mathcal{L}_{L1}(G)$$

- $\mathcal{L}_{cGAN}$ encourages the output to be indistinguishable from real target images.
- $\mathcal{L}_{L1}$ encourages pixel-level accuracy.
- Using L1 rather than L2 reduces blurring.

## Relationship

- Image-to-image translation is a core task in computer vision and graphics.
- It is typically implemented with [[generative-adversarial-network|conditional GANs]], though [[diffusion-model|diffusion models]] are increasingly used for higher quality.
- The U-Net generator and PatchGAN discriminator introduced by pix2pix are reused in many later vision models, including [[latent-diffusion-model|latent diffusion models]].
- [[knowledge-distillation|Distillation]] and [[transfer-learning|transfer learning]] from large image generators can now produce specialized image-to-image translators without training full GANs from scratch.
