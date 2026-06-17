# Positional Encoding

**Source:** *Attention Is All You Need* — Vaswani et al., 2017

Since [[self-attention]] is permutation-invariant (it has no built-in notion of sequence order), positional encodings are added to input embeddings to inject information about token position.

## Sinusoidal Encoding

The [[Transformer]] uses sine and cosine functions of different frequencies:

```
PE(pos, 2i)   = sin(pos / 10000^(2i/d_model))
PE(pos, 2i+1) = cos(pos / 10000^(2i/d_model))
```

This creates a geometric progression of wavelengths from 2π to 10000·2π. The key property: for any fixed offset k, `PE(pos+k)` can be expressed as a linear function of `PE(pos)`, making it easy for the model to learn relative position relationships.

## Learned vs. Fixed

The authors experimented with learned positional embeddings and found nearly identical results. Sinusoidal encodings were chosen because they may allow the model to extrapolate to sequence lengths beyond those seen during training.

## Usage

Positional encodings are summed with token embeddings at the bottom of both encoder and decoder stacks. They have the same dimension (d_model=512) as the embeddings. [[BERT]] and [[GPT-3]] use learned positional embeddings instead.
