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

## Relationship

InstructGPT is a direct response to the [[alignment]] problem in [[GPT-3]] and demonstrates the practical application of [[RLHF]]. It is an example of addressing the risks of [[homogenization]] and problematic [[emergence|emergent behaviors]] identified in the [[foundation-models]] report. The finding that a 1.3B aligned model beats a 175B unaligned one challenges pure [[scaling-laws]] reasoning.
