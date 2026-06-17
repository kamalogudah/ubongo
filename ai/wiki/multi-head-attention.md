# Multi-Head Attention

**Source:** *Attention Is All You Need* — Vaswani et al., 2017

Multi-head attention runs multiple [[self-attention]] functions in parallel on linearly projected versions of queries, keys, and values. The outputs are concatenated and projected again.

## Formula

```
MultiHead(Q,K,V) = Concat(head_1, ..., head_h) W^O
head_i = Attention(QW_i^Q, KW_i^K, VW_i^V)
```

With h=8 heads, each working in a d_k=d_v=64 dimensional subspace (d_model=512).

## Purpose

A single attention head averages across all representation subspaces, which inhibits the model from jointly attending to different types of information. Multi-head attention allows the model to:

- Attend to information from different representation subspaces at different positions
- Capture syntactic relationships (e.g., dependency parsing, anaphora resolution) in separate heads
- Handle semantic and positional patterns in parallel

## Impact

Multi-head attention is a core component of the [[Transformer]] architecture and is inherited by [[BERT]], [[GPT-3]], and virtually all subsequent [[foundation-models]].
