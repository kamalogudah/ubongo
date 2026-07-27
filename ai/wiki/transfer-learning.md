# Transfer Learning

**Source:** Radford, A., Narasimhan, K., Salimans, T., & Sutskever, I. (2018). *Improving Language Understanding by Generative Pre-Training.* OpenAI; Devlin, J., Chang, M-W., Lee, K., & Toutanova, K. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805.

Transfer learning is the machine-learning paradigm in which a model trained on one task or dataset is reused as the starting point for a different but related task. In modern deep learning, this usually means pre-training a large model on a broad, unlabeled dataset and then fine-tuning it on a smaller, task-specific labeled dataset.

## Pre-train then Fine-Tune

The dominant modern recipe has two stages:

1. **Pre-training:** Learn general representations from a large, often unlabeled or weakly labeled corpus.
2. **Fine-tuning:** Adapt the model to a specific task with a small amount of labeled data.

| Model | Pre-training objective | Fine-tuning task |
|---|---|---|
| GPT-1 | Left-to-right language modeling on BooksCorpus | Classification, entailment, similarity, multiple choice |
| [[BERT]] | Masked language modeling + next sentence prediction | GLUE, SQuAD, NER |
| ResNet | Image classification on ImageNet | Object detection, segmentation, medical imaging |
| [[clip|CLIP]] | Image-text contrastive learning on 400M pairs | Zero-shot image classification |

## Why Transfer Learning Works

- Large pre-training datasets provide broad, general features.
- Fine-tuning needs only a small task-specific head and a modest amount of data.
- The pre-trained model already knows syntax, semantics, visual patterns, or domain structure.
- Fine-tuning is computationally much cheaper than training from scratch.

## Variants

| Variant | Description | Example |
|---|---|---|
| **Fine-tuning all parameters** | Update the entire model on the target task | BERT fine-tuning |
| **Feature extraction** | Freeze the pre-trained body; train only a small classifier on top | ELMo |
| **Adapter layers** | Add small trainable layers between frozen pre-trained layers | Parameter-efficient fine-tuning |
| **Prompt tuning** | Optimize soft prompts while keeping the model frozen | Prefix tuning, prompt tuning |
| **Zero-shot transfer** | No task-specific training; model infers the task from the prompt | GPT-2, CLIP |

## Relationship

- [[foundation-models|Foundation models]] are the large pre-trained models that make transfer learning possible at scale.
- [[in-context-learning|In-context learning]] in [[GPT-3]] is an extreme form of transfer learning where no gradient updates are needed at all.
- [[knowledge-distillation|Knowledge distillation]] is a compression technique that transfers knowledge from one model to another, often as part of a broader transfer-learning pipeline.
- [[alphafold|AlphaFold]] uses transfer-learning principles: a model is pre-trained on known protein structures and then applied to predict new sequences.
- Transfer learning is one of the main drivers of the [[homogenization]] phenomenon identified in the foundation-models report: a few general models are adapted to many downstream tasks.
