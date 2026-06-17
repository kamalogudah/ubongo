# Next Sentence Prediction (NSP)

**Source:** *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding* — Devlin et al., 2019

Next Sentence Prediction is a binary classification pre-training task used in [[BERT]]. Given two sentences A and B, the model predicts whether B is the actual next sentence following A (IsNext) or a random sentence (NotNext).

## Procedure

- 50% of examples are true consecutive pairs (IsNext)
- 50% are random pairings (NotNext)
- The [CLS] token's final hidden state is used for classification

## Purpose

NSP was designed to improve performance on tasks requiring understanding of relationships between sentences, such as Question Answering (SQuAD) and Natural Language Inference (MNLI).

## Controversy

Later work (RoBERTA, Liu et al., 2019) showed that NSP may be unnecessary or even harmful — removing it sometimes matched or exceeded BERT's performance. The [[masked-language-modeling]] objective alone appears sufficient for many tasks. However, BERT's ablation studies showed NSP significantly helps QNLI, MNLI, and SQuAD.
