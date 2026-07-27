# Transformer

**Source:** *Attention Is All You Need* — Vaswani et al., 2017

The Transformer is a neural network architecture based solely on [[self-attention]] mechanisms, dispensing with recurrence and convolution entirely. It introduced the encoder-decoder structure using stacked [[multi-head-attention]] and position-wise feed-forward layers.

## Architecture

- **Encoder:** Stack of N=6 identical layers, each with multi-head self-attention + feed-forward network, residual connections, and layer normalization.
- **Decoder:** Stack of N=6 identical layers, same as encoder plus cross-attention over encoder output. Masked self-attention preserves autoregressive property.
- **Embeddings:** Learned token embeddings summed with [[positional-encoding]] to retain sequence order.
- **Output:** Linear layer + softmax over vocabulary.

## Key Innovations

- Replaced RNNs/CNNs entirely with attention — enables full parallelization during training.
- **Scaled Dot-Product Attention**: `Attention(Q,K,V) = softmax(QK^T / sqrt(d_k))V` — the Q/K dot product measures token-pair relevance; dividing by sqrt(d_k) prevents vanishing gradients in high dimensions.
- [[multi-head-attention|Multi-Head Attention]]: runs h=8 attention heads in parallel, concatenates outputs.

## Impact

The Transformer became the foundation for virtually all subsequent NLP models including [[BERT]], [[GPT-3]], and the broader class of [[foundation-models]]. It achieved 28.4 BLEU on WMT 2014 En→De and 41.8 BLEU on En→Fr, establishing new state-of-the-art at a fraction of previous training cost.

More recently, the Transformer architecture has served as the base for [[reasoning-model|reasoning models]] such as DeepSeek-R1. In these systems, the Transformer is not modified architecturally; instead, its inference-time behavior is shaped by reinforcement learning to produce long chain-of-thought traces, demonstrating that the same core architecture can support qualitatively different reasoning modes when combined with RL and test-time scaling.

The Transformer has also crossed into other modalities. [[clip|CLIP]] uses separate image and text Transformer encoders to learn multimodal representations. Vision Transformers (ViT) apply the architecture directly to image patches. Diffusion models such as [[latent-diffusion-model|Stable Diffusion]] use a Transformer-like U-Net backbone in latent space. This confirms the Transformer as a general-purpose architecture for sequence modeling across text, images, and multimodal data.
