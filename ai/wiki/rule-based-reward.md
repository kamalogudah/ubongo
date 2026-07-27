# Rule-Based Reward

**Source:** DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948v1 [cs.CL], 22 Jan 2025.

A rule-based reward is a training signal for reinforcement learning that is computed by an explicit, deterministic verifier rather than a learned model or human judgment. In reasoning-model training, rule-based rewards check whether the model's output satisfies concrete criteria such as correctness and format.

## Types of Rule-Based Reward

DeepSeek-R1-Zero uses two reward types:

| Reward | What it checks | Example |
|---|---|---|
| **Accuracy reward** | The final answer is correct | Math problem answer boxed; LeetCode solution passes tests |
| **Format reward** | The output follows the required structure | Reasoning is inside `<think>` tags; final answer is inside `<answer>` tags |

These rewards are cheap, scalable, and free from the biases of human labelers.

## Why Rule-Based Rewards Beat Neural Reward Models at Scale

DeepSeek-R1 tried process reward models (PRMs) and Monte Carlo Tree Search (MCTS) but abandoned both for large-scale RL. The reasons:

1. **Reward hacking:** Learned reward models can be gamed by the policy, especially when optimized over many RL steps.
2. **Step definition is hard:** For general reasoning, it is difficult to define what constitutes a single reasoning step.
3. **Annotation cost:** Manual annotation of intermediate steps does not scale; automatic annotation is unreliable.
4. **Pipeline complexity:** Training and retraining a reward model adds cost and failure modes.

Rule-based rewards avoid these issues by relying on verifiable ground truth (math answers, code test outcomes) rather than learned proxies.

## Limitations

- Only works when ground-truth verification is cheap and reliable
- Cannot directly optimize for style, helpfulness, or harmlessness
- May encourage format gaming if the format reward is too rigid
- Hard to apply to open-ended generation, creative writing, or subjective tasks

## Combining with Preference Rewards

DeepSeek-R1's final training stage combines rule-based rewards for reasoning data with learned reward models for general data. This layered approach uses:

- Rule-based rewards where verification is objective (math, code, logic)
- Reward models where judgment is nuanced (helpfulness, harmlessness, style)

## Relationship

- Rule-based rewards are an alternative to the learned reward models used in [[rlhf|RLHF]] and [[instructgpt|InstructGPT]].
- They enable [[grpo|GRPO]] to train [[reasoning-model|reasoning models]] without human feedback.
- They are a form of automated [[verifiable-goal|verifiable goal]]: the reward signal is an external check on the model's output.
- In [[ai-agentic-programming|AI agentic programming]], rule-based rewards resemble test-execution feedback: pass/fail signals that can drive RL without human judgment.
