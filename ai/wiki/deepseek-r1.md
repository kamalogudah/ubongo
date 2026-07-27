# DeepSeek-R1

**Source:** DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948v1 [cs.CL], 22 Jan 2025.

DeepSeek-R1 is a family of open-source reasoning models developed by DeepSeek-AI. It includes DeepSeek-R1-Zero (trained with pure reinforcement learning and no supervised fine-tuning), DeepSeek-R1 (a refined model using cold-start data and multi-stage training), and a set of smaller distilled dense models derived from DeepSeek-R1.

## Model Family

| Model | Training | Size | Notable Result |
|---|---|---|---|
| **DeepSeek-R1-Zero** | Pure RL on base model, no SFT | 671B MoE (37B activated) | 71.0% pass@1 AIME 2024; 86.7% cons@64 |
| **DeepSeek-R1** | Cold start → RL → SFT → RL | 671B MoE (37B activated) | 79.8% pass@1 AIME 2024; comparable to OpenAI-o1-1217 |
| **DeepSeek-R1-Distill-Qwen-32B** | SFT on DeepSeek-R1 outputs | 32B dense | 72.6% pass@1 AIME 2024 |
| **DeepSeek-R1-Distill-Llama-70B** | SFT on DeepSeek-R1 outputs | 70B dense | 70.0% pass@1 AIME 2024 |

## DeepSeek-R1-Zero: Pure RL on the Base Model

DeepSeek-R1-Zero starts from DeepSeek-V3-Base and applies large-scale RL without any supervised fine-tuning. The training uses:

- **[[grpo|Group Relative Policy Optimization (GRPO)]]** as the RL algorithm
- **[[rule-based-reward|Rule-based rewards]]:** accuracy reward (is the answer correct?) and format reward (is reasoning inside `<think>` tags?)
- No separate critic or reward model

Despite having no human demonstrations, DeepSeek-R1-Zero develops self-verification, reflection, and long chain-of-thought reasoning. Its AIME 2024 pass@1 score rises from 15.6% to 71.0% over training. However, it suffers from poor readability and language mixing.

## DeepSeek-R1: Multi-Stage Pipeline

To fix DeepSeek-R1-Zero's weaknesses and push performance further, DeepSeek-R1 uses four stages:

1. **Cold start:** Fine-tune DeepSeek-V3-Base on thousands of high-quality long CoT examples to improve readability and provide a stable RL starting point.
2. **Reasoning-oriented RL:** Apply the same RL recipe as R1-Zero, plus a language-consistency reward to reduce mixing.
3. **Rejection sampling + SFT:** Generate ~600k reasoning examples via rejection sampling from the RL checkpoint and mix in ~200k non-reasoning examples (writing, factual QA, self-cognition).
4. **RL for all scenarios:** Final RL stage using rule-based rewards for reasoning data and reward models for general helpfulness/harmlessness alignment.

The result matches OpenAI-o1-1217 on math, code, and scientific reasoning benchmarks while remaining open source.

## Distilled Models

DeepSeek-R1's reasoning outputs were used to fine-tune smaller Qwen2.5 and Llama3 models via supervised fine-tuning only (no RL). The distilled models set new records for dense models:

- DeepSeek-R1-Distill-Qwen-7B outperforms QwQ-32B-Preview on AIME 2024
- DeepSeek-R1-Distill-Qwen-32B approaches o1-mini on reasoning tasks
- Distillation outperformed training the same small base model with large-scale RL

## Benchmark Results

| Benchmark | DeepSeek-R1 | OpenAI-o1-1217 | DeepSeek-V3 |
|---|---|---|---|
| AIME 2024 (pass@1) | 79.8% | 79.2% | 39.2% |
| MATH-500 (pass@1) | 97.3% | 96.4% | 90.2% |
| Codeforces (percentile) | 96.3% | 96.6% | 58.7% |
| SWE-Bench Verified (resolved) | 49.2% | 48.9% | 42.0% |
| MMLU (pass@1) | 90.8% | 91.8% | 88.5% |
| GPQA Diamond (pass@1) | 71.5% | 75.7% | 59.1% |

## Limitations

- General capabilities (function calling, multi-turn conversation, complex role-play, JSON output) lag behind DeepSeek-V3.
- Optimized primarily for Chinese and English; other languages can trigger language mixing.
- Sensitive to prompts — few-shot prompting degrades performance.
- Software-engineering performance is limited because long SWE-Bench evaluations are expensive to run inside the RL loop.
- Safety RL improved harmlessness but measurably reduced Chinese factual QA accuracy.

## Relationship

- DeepSeek-R1 is a [[reasoning-model|reasoning model]] built on the [[transformer|Transformer]]-based [[foundation-models|foundation model]] DeepSeek-V3.
- It demonstrates [[test-time-scaling|test-time scaling]] by generating long chain-of-thought traces at inference time.
- Its training uses [[grpo|GRPO]], a sample-efficient RL algorithm that avoids a separate critic model.
- It provides an alternative to the [[rlhf|RLHF]] pipeline used in [[instructgpt|InstructGPT]], using [[rule-based-reward|rule-based rewards]] instead of human preferences.
- Its open-source release and [[knowledge-distillation|distilled]] checkpoints challenge the closed-release practices of [[gpt-3|GPT-3]] and OpenAI's o1.
