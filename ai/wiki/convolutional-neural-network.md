# Convolutional Neural Network (CNN)

**Source:** Isola, P., Zhu, J-Y., Zhou, T., & Efros, A. A. (2017). *Image-to-Image Translation with Conditional Adversarial Networks.* arXiv:1611.07004 [cs.CV]; Senior, A. W., et al. (2020). *Improved protein structure prediction using potentials from deep learning.* Nature 577, 706–710.

A convolutional neural network (CNN) is a neural network architecture designed to process grid-like data such as images. It uses convolutional layers that apply learnable filters to local patches of the input, sharing parameters across spatial locations and exploiting translation invariance.

## Why CNNs Work for Images

| Property | How CNNs exploit it |
|---|---|
| **Local connectivity** | Each filter looks at a small receptive field |
| **Parameter sharing** | The same filter slides across the whole image |
| **Translation invariance** | A feature detected anywhere is detected everywhere |
| **Hierarchical features** | Early layers detect edges; deeper layers detect objects and scenes |

## Typical CNN Components

- **Convolutional layer:** applies a set of learnable filters to the input
- **Activation function:** usually ReLU, introduces non-linearity
- **Pooling layer:** reduces spatial dimensions (max pooling, average pooling)
- **Batch normalization:** stabilizes training and speeds convergence
- **Fully connected layer:** used at the end for classification or regression

## Modern CNN Backbones

| Model | Notable feature |
|---|---|
| AlexNet (2012) | First deep CNN to dominate ImageNet |
| VGGNet (2014) | Very deep, uniform 3×3 convolutions |
| ResNet (2015) | Skip connections solve vanishing gradients |
| U-Net (2015) | Encoder-decoder with skip connections for dense prediction |
| EfficientNet (2019) | Compound scaling of depth, width, resolution |

## Uses Beyond Classification

- **Image generation:** CNNs are the backbone of [[generative-adversarial-network|GANs]] and [[latent-diffusion-model|diffusion models]] (e.g., U-Net in Stable Diffusion)
- **Dense prediction:** segmentation, depth estimation, image-to-image translation
- **Protein structure prediction:** AlphaFold uses a CNN-like architecture to predict residue-residue distances from multiple sequence alignments
- **Feature extraction:** pre-trained CNNs provide visual representations for downstream tasks

## Relationship

- CNNs were the dominant architecture in computer vision before the rise of Vision Transformers.
- They are the standard building block in many [[generative-adversarial-network|GANs]], [[variational-autoencoder|VAEs]], and [[latent-diffusion-model|latent diffusion models]].
- [[clip|CLIP]] uses a Transformer-based vision encoder, but earlier vision-language work relied on CNN backbones.
- [[transformer|Transformers]] are increasingly replacing CNNs in vision, but CNNs remain efficient and widely used for dense prediction tasks.
