# Foundation Models

**Source:** *On the Opportunities and Risks of Foundation Models* — Bommasani et al., 2021 (Stanford CRFM)

A foundation model is any model trained on broad data (generally using self-supervision at scale) that can be adapted to a wide range of downstream tasks. The term emphasizes both the central importance and the incomplete character of these models — they are a foundation upon which task-specific systems are built.

## Defining Properties

- **Trained at scale** on broad, unlabeled data via self-supervision
- **Adaptable** to many downstream tasks (via fine-tuning, [[in-context-learning]], or prompting)
- **Incomplete** on their own — they require adaptation for specific use
- Examples: [[BERT]], [[GPT-3]], [[clip|CLIP]], DALL-E, [[latent-diffusion-model|Stable Diffusion]], [[alphafold|AlphaFold]]

## Two Central Concepts

### [[Emergence]]
Behavior that is implicitly induced by scale rather than explicitly constructed. Examples include [[in-context-learning]] in [[GPT-3]], which was neither trained for nor anticipated. Emergence is "both the source of scientific excitement and anxiety about unanticipated consequences."

### [[Homogenization]]
Consolidation of methodologies around a single model class. Almost all state-of-the-art NLP models are now adapted from one of a few foundation models. This provides leverage (improvements benefit everyone) but creates single points of failure (all systems inherit the same biases and defects).

## The Ecosystem

Foundation models exist within a pipeline from *data creation → data curation → training → adaptation → deployment*. Social impact depends on decisions made at every stage, not just the model itself. People occupy both ends — as the source of data and as recipients of benefits/harms.

## Distillation from Foundation Models

DeepSeek-R1 (DeepSeek-AI, 2025) shows that the reasoning patterns discovered by a large foundation model (671B MoE) can be distilled into much smaller dense models (1.5B–70B). The distilled models are trained only with supervised fine-tuning on the large model's reasoning outputs, without an additional RL stage. Surprisingly, the distilled models outperform small models trained with the same large-scale RL recipe:

- DeepSeek-R1-Distill-Qwen-7B (7B parameters) achieves 55.5% on AIME 2024, surpassing QwQ-32B-Preview (32B)
- DeepSeek-R1-Distill-Qwen-32B scores 72.6% on AIME 2024, outperforming DeepSeek-R1-Zero-Qwen-32B (47.0%)

This demonstrates that foundation models can act as "teachers" that compress advanced capabilities into smaller, cheaper deployable models, and that distillation can be more compute-efficient than rediscovering the same capability through RL on a small model.

## Key Concerns

- **Centralization:** Training occurs almost exclusively in industry due to compute requirements.
- **Loss of accessibility:** DeepSeek-R1's open-source release of the base model and distilled checkpoints partially counteracts this, but frontier training still requires enormous resources.
- **Hard to evaluate:** Emergent properties make it difficult to predict capabilities and failure modes.
- **Sociotechnical nature:** Requires interdisciplinary collaboration (CS, social science, ethics, law).

## Relationship to Other Papers

- Coins the term "foundation models" to describe the paradigm exemplified by [[BERT]] and [[GPT-3]]
- [[InstructGPT]] addresses the [[alignment]] problem within the foundation model ecosystem
- The [[Transformer]] architecture is the technological enabler of foundation models
- [[clip|CLIP]] extends the paradigm to vision-language: a single model trained on image-text pairs zero-shot transfers to dozens of vision benchmarks
- [[latent-diffusion-model|Stable Diffusion]] shows that foundation-model principles apply to image generation: a pretrained autoencoder provides a latent space, and a diffusion model learns the prior
- [[alphafold|AlphaFold]] applies the same pre-train-then-transfer logic to structural biology, learning protein structure from sequence and evolutionary data
- [[reasoning-model|Reasoning models]] extend the foundation-model paradigm by adding a test-time scaling stage: the same foundation model can express stronger reasoning by generating longer chain-of-thought outputs at inference time
- [[knowledge-distillation|Distillation]] from foundation models is a practical way to deploy advanced capabilities in resource-constrained environments
