# InstructGPT

**Source:** *Training language models to follow instructions with human feedback* — Ouyang et al., 2022

InstructGPT is a family of models (1.3B, 6B, 175B) created by fine-tuning [[GPT-3]] with [[RLHF]] (Reinforcement Learning from Human Feedback). The goal is to align language models with user intent — making them more helpful, honest, and harmless.

## Training Process

1. **Supervised Fine-Tuning (SFT):** Fine-tune GPT-3 on 13k human-written demonstrations of desired behavior.
2. **Reward Model (RM):** Train on 33k human rankings of model outputs to predict human preference.
3. **PPO:** Optimize the SFT model against the reward model using Proximal Policy Optimization.
4. **PPO-ptx variant:** Mixes in pretraining gradients to prevent regression on NLP benchmarks.

## Key Results

- 1.3B InstructGPT preferred over 175B GPT-3 (85% win rate)
- ~2x more truthful + informative answers on TruthfulQA
- ~50% fewer hallucinations on closed-domain tasks
- 25% less toxic output (with respectful prompt)
- Generalizes to held-out labeler preferences
- Can follow instructions in different languages and for code generation

## Limitations

- Does not significantly reduce bias compared to GPT-3
- Can be more toxic when explicitly prompted for toxic content
- Reflects preferences of the labeler group, not universal values
- Still makes simple mistakes
- The SFT-first pipeline assumes high-quality human demonstrations are available, which is not true for all reasoning domains

## Contrast with Pure-RL Reasoning Models

DeepSeek-R1-Zero (DeepSeek-AI, 2025) inverts the InstructGPT recipe. It applies reinforcement learning directly to the base model with **no supervised fine-tuning step** and no human preference data. Where InstructGPT uses SFT to initialize the model before RL, DeepSeek-R1-Zero uses RL to discover reasoning behavior from scratch. The results challenge the assumption that SFT is a prerequisite for instruction-following or reasoning:

- DeepSeek-R1-Zero reaches 71.0% pass@1 on AIME 2024 (rising to 86.7% with majority voting), comparable to OpenAI-o1-0912
- Reasoning behaviors such as reflection and self-verification emerge naturally rather than being demonstrated through SFT
- The model's main weaknesses — poor readability and language mixing — are addressed in DeepSeek-R1 by adding a small amount of cold-start data

This suggests the SFT → RM → PPO pipeline is sufficient but not necessary for alignment. For tasks with verifiable outcomes, rule-based RL may be both more scalable and more effective.

## Relationship

InstructGPT is a direct response to the [[alignment]] problem in [[GPT-3]] and demonstrates the practical application of [[RLHF]]. It is an example of addressing the risks of [[homogenization]] and problematic [[emergence|emergent behaviors]] identified in the [[foundation-models]] report. The finding that a 1.3B aligned model beats a 175B unaligned one challenges pure [[scaling-laws]] reasoning.

DeepSeek-R1 adds a second challenge: a model trained without SFT or human feedback can match o1-level reasoning, suggesting that alignment quality and reasoning capability can be decoupled from the SFT + RLHF recipe when the reward signal is verifiable.
