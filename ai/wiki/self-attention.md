# Self-Attention

**Source:** *Attention Is All You Need* — Vaswani et al., 2017

Self-attention (also called intra-attention) relates different positions of a single sequence to compute a representation. Each position can directly attend to every other position, creating a global receptive field with a constant number of sequential operations.

## Mechanism

Given queries (Q), keys (K), and values (V) all derived from the same sequence:
1. Compute dot products between every query and every key.
2. Scale by `1/sqrt(d_k)` to prevent vanishing gradients in softmax.
3. Apply softmax to obtain attention weights.
4. Weighted sum of values produces output for each position.

## Advantages over RNNs and CNNs

| Property | Self-Attention | Recurrent | Convolutional |
|---|---|---|---|
| Complexity per layer | O(n²·d) | O(n·d²) | O(k·n·d²) |
| Sequential ops | O(1) | O(n) | O(1) |
| Max path length | O(1) | O(n) | O(log_k(n)) |

Self-attention connects all positions in constant time, eliminating the long-range dependency problem inherent in RNNs. The quadratic complexity in sequence length is the main limitation, addressed by [[Transformer]]'s [[multi-head-attention]] and subsequent sparse attention variants.

## Related Concepts

- [[multi-head-attention]] — running multiple self-attention layers in parallel
- [[positional-encoding]] — injected because self-attention is permutation-invariant
- [[foundation-models]] — all major architectures use self-attention as core building block
