# Scaling Laws

**Source:** *Language Models are Few-Shot Learners* — Brown et al., 2020; also referenced throughout all five papers

Scaling laws describe the empirical relationship between model size, dataset size, compute budget, and performance for [[Transformer]]-based language models. They show that validation loss follows a smooth power-law trend as compute increases, with no signs of diminishing returns at the scales tested.

## Key Findings (from [[GPT-3]] and Kaplan et al., 2020)

- Larger models are more sample-efficient — they need fewer tokens per parameter to reach a given loss.
- Performance scales as a power-law with compute, model size, and data size independently.
- The 175B [[GPT-3]] continued the power-law trend observed in models 1000x smaller.
- In-context learning ability improves smoothly with model scale; the gap between zero-shot and few-shot grows with model size.

## Scaling in the Papers

| Paper | Parameters | Training Compute |
|---|---|---|
| [[Transformer]] (2017) | 65M (base), 213M (big) | 8 P100 GPUs × 3.5 days |
| [[BERT]] (2019) | 110M (base), 340M (large) | 16 TPUs × 4 days |
| GPT-2 (Radford et al., 2019) | 1.5B | Thousands of days on V100s |
| [[GPT-3]] (2020) | 175B | Thousands of V100 GPUs |
| [[InstructGPT]] (2022) | 1.3B–175B | Fine-tuning on GPT-3 |
| [[clip|CLIP]] (2021) | Image + text Transformer encoders | Trained on 400M (image, text) pairs |
| [[latent-diffusion-model|Stable Diffusion]] (2022) | U-Net + VAE | Training in latent space, not pixel space |
| [[alphafold|AlphaFold]] (2020) | Deep CNN | Trained on PDB structures + MSAs |
| DeepSeek-R1 (2025) | 671B total / 37B activated (MoE) | RL on DeepSeek-V3-Base |

## Test-Time Scaling: A New Dimension

DeepSeek-R1 (DeepSeek-AI, 2025) introduces a different scaling axis: **test-time scaling** (also called inference-time scaling). Instead of training a larger model, the model is allowed to generate longer chain-of-thought reasoning traces at inference time. DeepSeek-R1-Zero naturally learns to allocate more thinking time to harder problems, increasing response length from hundreds to thousands of tokens as training progresses.

This decouples capability from parameter count:

- The same base model can solve harder problems by reasoning longer
- Performance improves with the amount of test-time computation, not just training compute
- Benchmark gains on AIME 2024 come partly from extended reasoning traces, not just scale

Test-time scaling is the mechanism behind OpenAI's o1 series and DeepSeek-R1. It complements training-time scaling laws by adding a second knob: how long the model thinks before answering.

## Relationship to Emergence

Scaling laws suggest that increasing model size predictably improves cross-entropy loss. However, certain abilities like [[in-context-learning]] appear to be [[emergence|emergent]] — they don't improve gradually but suddenly appear at a threshold scale, creating uncertainty about what further scaling will unlock. DeepSeek-R1 shows that test-time scaling can also produce emergent behaviors: reflection, self-verification, and long chain-of-thought reasoning appear as the model is allowed more inference-time computation.

## Controversies

- [[BERT]]'s results showed scale helps even on very small datasets (MRPC with 3.6k examples), which was surprising.
- The [[foundation-models]] report warns that scaling also scales risks (bias, toxicity, environmental cost).
- [[InstructGPT]] demonstrated that a small aligned model (1.3B) can outperform a large unaligned one (175B), suggesting alignment quality may be as important as raw scale.
- DeepSeek-R1 demonstrates that a 671B MoE model with test-time scaling can match OpenAI-o1-1217 on reasoning benchmarks, suggesting that inference-time compute is a new scaling dimension competitive with training larger models.
- [[clip|CLIP]] and [[latent-diffusion-model|Stable Diffusion]] show that scaling also applies outside NLP: vision-language contrastive learning and latent diffusion both benefit from large data and compute, but they also reveal that scaling in pixel space is wasteful compared to learned latent spaces.
