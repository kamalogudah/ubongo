# Self-Supervised Learning

**Source:** Devlin, J., Chang, M-W., Lee, K., & Toutanova, K. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805; Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020.

Self-supervised learning is a form of machine learning in which a model learns useful representations from data without human-provided labels. The model generates its own supervisory signal from the structure of the data — for example, by predicting a masked portion of an input, reconstructing a corrupted input, or predicting whether two inputs are related.

## Core Idea

Instead of relying on expensive human annotations, self-supervised learning designs pretext tasks that use the data itself as labels:

| Pretext task | Supervisory signal | Example models |
|---|---|---|
| **Masked token prediction** | Predict masked words from context | [[BERT]], RoBERTa |
| **Autoregressive next-token prediction** | Predict next word given previous words | GPT-1, [[GPT-3]] |
| **Contrastive pairing** | Predict whether two augmented views come from the same source | SimCLR, MoCo, [[clip|CLIP]] |
| **Image reconstruction** | Reconstruct an image from a compressed or corrupted version | Autoencoders, VAEs |
| **Relative patch prediction** | Predict spatial relationship between image patches | Context encoders |

## Why It Matters

- Scales to much larger datasets than supervised learning because no human labels are required.
- Learns general-purpose representations that transfer well to downstream tasks.
- Enables the foundation-model paradigm: pre-train once on unlabeled data, then adapt to many tasks.

## Self-Supervised Learning in Foundation Models

[[BERT]] is trained on two self-supervised objectives: masked language modeling and next sentence prediction. The model learns deep bidirectional representations from unlabeled text.

[[GPT-3]] and GPT-1 use autoregressive language modeling as the self-supervised objective: predict the next token given all previous tokens.

[[clip|CLIP]] uses a contrastive self-supervised objective: predict which caption in a batch matches which image. The model learns aligned image-text representations from 400 million internet image-text pairs.

## Relationship to Supervised and Unsupervised Learning

| Paradigm | Labels | Example |
|---|---|---|
| **Supervised learning** | Human-provided labels | ImageNet classification |
| **Self-supervised learning** | Supervisory signal derived from data itself | BERT masked LM, CLIP contrastive learning |
| **Unsupervised learning** | No labels; often discovers structure | Clustering, dimensionality reduction |

Self-supervised learning is sometimes considered a subset of unsupervised learning because it uses unlabeled data, but the term emphasizes that the model is trained on a specific predictive task with automatically generated labels.

## Relationship

- Self-supervised learning is the dominant training paradigm for [[foundation-models|foundation models]] in NLP and computer vision.
- It enables [[transfer-learning|transfer learning]]: a model pre-trained on a self-supervised task is adapted to downstream tasks with small amounts of labeled data.
- [[contrastive-learning|Contrastive learning]] is a major family of self-supervised learning objectives.
- In [[ai-agentic-programming|AI agentic programming]], self-supervised pre-trained models provide the base capabilities that agents build on.
- Self-supervised objectives such as masked language modeling are an alternative to explicit human annotation, and they are a key driver of model [[scaling-laws|scaling]].
