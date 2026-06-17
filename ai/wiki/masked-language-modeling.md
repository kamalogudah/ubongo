# Masked Language Modeling (MLM)

**Source:** *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding* — Devlin et al., 2019

Masked Language Modeling is a pre-training objective that randomly masks tokens in the input and trains the model to predict them from their context, inspired by the Cloze task (Taylor, 1953). It enables deep bidirectional representation learning, unlike standard left-to-right language models.

## Procedure

1. Randomly select 15% of token positions for prediction.
2. Replace selected tokens:
   - 80% → `[MASK]` token
   - 10% → random token
   - 10% → unchanged token
3. Predict the original vocabulary id using cross-entropy loss.

The random replacement strategy forces the model to maintain a contextual representation of every token, since it never knows which tokens will be predicted or replaced.

## Advantages

- Enables bidirectional conditioning (left and right context simultaneously)
- Forces deeper understanding than unidirectional LMs
- Works at scale on unlabeled text

## Disadvantages (as noted in [[BERT]] and follow-up work)

- Creates a mismatch between pre-training and fine-tuning (the [MASK] token doesn't appear during fine-tuning)
- Only 15% of tokens are predicted per batch, requiring more training steps
- [[GPT-3]] avoids this by using autoregressive (left-to-right) language modeling instead

## Relationship

MLM is a core component of [[BERT]] and a defining technique in the [[foundation-models]] paradigm. It influenced many successors including RoBERTa, ALBERT, and T5.
