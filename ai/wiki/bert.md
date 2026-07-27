# BERT (Bidirectional Encoder Representations from Transformers)

**Source:** *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding* — Devlin et al., 2019

BERT is a language representation model designed to pre-train deep bidirectional representations from unlabeled text. Unlike left-to-right language models, BERT conditions on both left and right context in all layers using [[masked-language-modeling]] (MLM).

## Key Features

- **Architecture:** Multi-layer bidirectional [[Transformer]] encoder. BERT_BASE: L=12, H=768, A=12, 110M params. BERT_LARGE: L=24, H=1024, A=16, 340M params.
- **Pre-training tasks:**
  1. [[masked-language-modeling]] — 15% of tokens masked, model predicts them from context
  2. [[next-sentence-prediction]] — predict if sentence B follows sentence A
- **Input representation:** Token embeddings + segment embeddings + [[positional-encoding]] (learned). Special tokens: [CLS] (classification), [SEP] (separator).
- **Fine-tuning:** Add a single output layer for downstream tasks; all parameters fine-tuned end-to-end.

## Impact

BERT achieved state-of-the-art on 11 NLP tasks, including GLUE (80.5%, +7.7% absolute improvement), SQuAD v1.1 F1 (93.2), and SQuAD v2.0 F1 (83.1). It demonstrated that bidirectional pre-training is superior to unidirectional approaches like OpenAI GPT.

## Relationship to Other Papers

- Enabled by the [[Transformer]] architecture
- BERT's fine-tuning paradigm contrasts with [[GPT-3]]'s [[in-context-learning]] approach (no gradient updates)
- It also contrasts with GPT-1's "generative pre-training + supervised fine-tuning" recipe: BERT uses bidirectional masked LM rather than left-to-right generation, which Devlin et al. argue is better for sentence-level and token-level understanding tasks
- Classified as a [[foundation-models|foundation model]] by Bommasani et al.
- Shows that scale + bidirectional pre-training matter more than task-specific architectures
- Together with GPT-1/2, BERT helped establish [[transfer-learning|transfer learning]] via pre-training as the dominant NLP paradigm
