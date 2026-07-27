# Reinforcement Learning from Human Feedback (RLHF)

**Source:** *Training language models to follow instructions with human feedback* — Ouyang et al., 2022

RLHF is a technique for aligning language models with human preferences by using human feedback as a reward signal. It was applied to [[GPT-3]] to produce [[InstructGPT]].

## Three Steps

### Step 1: Supervised Fine-Tuning (SFT)
Collect human-written demonstrations of desired behavior on a diverse set of prompts (13k examples). Fine-tune GPT-3 on these demonstrations using standard supervised learning.

### Step 2: Reward Model (RM)
Collect human rankings of model outputs (33k comparisons). Train a reward model to predict which output a human would prefer. The RM takes a prompt + response and outputs a scalar reward.

### Step 3: Proximal Policy Optimization (PPO)
Fine-tune the SFT model using RL to maximize the reward model's score, with a KL penalty to stay close to the SFT model and prevent reward over-optimization.

## Key Results

- **1.3B InstructGPT preferred over 175B GPT-3** on human evaluation (despite 100x fewer parameters)
- 85% win rate vs. GPT-3; 71% win rate vs. few-shot GPT-3
- ~50% reduction in hallucination rate (21% vs. 41%)
- Improved truthfulness on TruthfulQA (2x more truthful + informative answers)
- 25% fewer toxic outputs when prompted to be respectful
- Small regressions on some NLP benchmarks (mitigated by PPO-ptx: mixing in pretraining gradients)

## Limitations

- Does not significantly reduce bias (similar to GPT-3 on Winogender, CrowS-Pairs)
- Can increase toxicity when explicitly prompted for toxic content
- Alignment reflects the preferences of the labeler group, not universal human values
- Still makes simple mistakes (fails to follow instructions, makes up facts)
- Human preference labels are expensive and do not scale to tasks with objectively verifiable answers (math, code, formal logic)

## Alternative: Reinforcement Learning without Human Feedback

DeepSeek-R1 (DeepSeek-AI, 2025) challenges the assumption that RL alignment requires human feedback. DeepSeek-R1-Zero is trained with pure RL using **rule-based rewards** (correctness + format) and no supervised fine-tuning or human preference data. The resulting model develops self-verification, reflection, and long chain-of-thought reasoning — capabilities usually produced by SFT + RLHF pipelines.

Key differences from RLHF:

| Aspect | RLHF (InstructGPT) | DeepSeek-R1-Zero |
|---|---|---|
| Reward source | Human preference rankings | Rule-based verifiers |
| Preliminary step | Supervised fine-tuning on demonstrations | None — RL directly on base model |
| Critic model | Separate reward model | None — [[grpo|GRPO]] uses group-relative baseline |
| Optimization target | Helpfulness, harmlessness, honesty | Correctness and output structure |
| Failure mode | Reward hacking on learned reward model | Poor readability, language mixing |

This does not replace RLHF for general-purpose alignment, but it shows that for verifiable reasoning domains, human feedback is not necessary to elicit powerful aligned behavior.

## Relationship

RLHF directly addresses the [[alignment]] problem raised by [[GPT-3]] and the risks identified in the [[foundation-models]] report. It provides a method to steer [[emergence|emergent behaviors]] toward human intent. DeepSeek-R1 complements this picture by showing that rule-based RL can align reasoning behavior in domains where ground-truth verification is available.
