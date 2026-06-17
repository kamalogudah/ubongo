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
| [[GPT-3]] (2020) | 175B | Thousands of V100 GPUs |
| [[InstructGPT]] (2022) | 1.3B–175B | Fine-tuning on GPT-3 |

## Relationship to Emergence

Scaling laws suggest that increasing model size predictably improves cross-entropy loss. However, certain abilities like [[in-context-learning]] appear to be [[emergence|emergent]] — they don't improve gradually but suddenly appear at a threshold scale, creating uncertainty about what further scaling will unlock.

## Controversies

- [[BERT]]'s results showed scale helps even on very small datasets (MRPC with 3.6k examples), which was surprising.
- The [[foundation-models]] report warns that scaling also scales risks (bias, toxicity, environmental cost).
- [[InstructGPT]] demonstrated that a small aligned model (1.3B) can outperform a large unaligned one (175B), suggesting alignment quality may be as important as raw scale.
