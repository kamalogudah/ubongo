# Test-Time Scaling

**Source:** DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948v1 [cs.CL], 22 Jan 2025; OpenAI (2024). o1 series.

Test-time scaling is the practice of improving a language model's output quality by allowing it to use more computation at inference time, typically by generating a longer reasoning trace before answering. It decouples capability from parameter count: a model can solve harder problems by thinking longer, not just by being larger.

## Core Idea

Traditional scaling focuses on training-time compute: bigger models, more data, longer training. Test-time scaling adds a second axis — inference-time compute — by letting the model generate more tokens (reasoning steps, self-checks, alternative attempts) before producing the final output.

> "OpenAI's o1 series models were the first to introduce inference-time scaling by increasing the length of the Chain-of-Thought reasoning process." — DeepSeek-AI, 2025

## Mechanisms

| Mechanism | How it works |
|---|---|
| **Longer chain-of-thought** | Model generates an extended reasoning trace in special tokens |
| **Self-reflection** | Model revisits and corrects earlier steps within the trace |
| **Self-verification** | Model checks intermediate results before finalizing |
| **Sampling multiple candidates** | Generate N reasoning traces and select or aggregate the best |
| **Majority voting** | cons@64 — take the most common final answer across 64 samples |

DeepSeek-R1-Zero naturally learns to use more test-time compute: its average response length grows throughout RL training as it encounters harder problems.

## Training-Time vs. Test-Time Scaling

| Dimension | Training-Time Scaling | Test-Time Scaling |
|---|---|---|
| Knob | Model size, data, training steps | Tokens generated per query |
| Cost paid | Once, at training time | Per query, at inference time |
| What improves | General representation and knowledge | Quality on the specific problem instance |
| Tradeoff | Large upfront cost, cheap inference | Smaller model, expensive per-query inference |
| Example | GPT-3 175B | DeepSeek-R1 generating 32k tokens to solve one problem |

## Empirical Evidence

DeepSeek-R1-Zero shows test-time scaling in action:

- AIME 2024 pass@1 improves from 15.6% to 71.0% as the model learns to reason longer
- With majority voting over 64 samples (cons@64), performance rises to 86.7%
- The same base model (DeepSeek-V3-Base) expresses far stronger reasoning when allowed to generate long CoT traces

This demonstrates that some capabilities are latent in the base model and are unlocked by inference-time search, not only by additional training.

## Relationship to Scaling Laws

Test-time scaling complicates the classical [[scaling-laws|scaling-law]] picture. [[GPT-3]] showed that loss scales predictably with model size and training compute. DeepSeek-R1 shows that performance on reasoning tasks also scales with the amount of inference-time computation. The most capable systems may therefore combine large models *and* extensive test-time search.

## Limitations

- **Latency:** Long reasoning traces make responses much slower.
- **Cost:** Per-query token consumption can be orders of magnitude higher.
- **Readability:** Long traces may be hard for humans to audit.
- **Not universal:** Test-time scaling helps most on problems with verifiable answers (math, code, logic); it is less proven for open-ended creative tasks.

## Relationship

- Test-time scaling is the central mechanism behind [[reasoning-model|reasoning models]] such as OpenAI o1 and DeepSeek-R1.
- It depends on [[chain-of-thought|chain-of-thought reasoning]] to structure the additional computation.
- It can be combined with [[knowledge-distillation|distillation]]: a small distilled model can reason longer at test time to punch above its parameter-class weight.
- In [[ai-agentic-programming|AI agentic programming]], test-time scaling is analogous to allowing an agent to explore multiple plans before committing to an action.
