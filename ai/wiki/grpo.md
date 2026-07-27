# Group Relative Policy Optimization (GRPO)

**Source:** Shao, Z., et al. (2024). *DeepSeekMath: Pushing the Limits of Mathematical Reasoning in Open Language Models.* arXiv:2402.03300; DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948v1 [cs.CL], 22 Jan 2025.

Group Relative Policy Optimization (GRPO) is a reinforcement-learning algorithm designed to train language models on reasoning tasks without maintaining a separate critic model the same size as the policy. It estimates the advantage of each output by comparing it to other outputs generated for the same prompt within a group.

## Why GRPO Exists

Standard RL for language models, such as PPO used in [[rlhf|RLHF]], requires a critic model that estimates the value of each state. The critic is typically the same size as the policy, doubling training cost. GRPO removes the critic by using a group of outputs from the same prompt to estimate a relative baseline.

## How GRPO Works

For each question $q$:

1. Sample a group of outputs $\{o_1, o_2, ..., o_G\}$ from the old policy.
2. Compute a reward $r_i$ for each output using a rule-based verifier.
3. Calculate the advantage for each output as its reward relative to the group:

$$A_i = \frac{r_i - \text{mean}(\{r_1, r_2, ..., r_G\})}{\text{std}(\{r_1, r_2, ..., r_G\})}$$

4. Update the policy to maximize the clipped objective with a KL penalty against a reference policy.

The group-relative baseline replaces the learned value function, reducing memory and compute requirements.

## Advantages

| Advantage | Explanation |
|---|---|
| **No critic model** | Cuts roughly half the compute and memory of PPO-style RL |
| **Simple reward sources** | Works with rule-based rewards (correctness, format) rather than learned reward models |
| **Stable baselines** | Comparing outputs from the same prompt controls for prompt difficulty |
| **Scales to long reasoning** | Suitable for training models that generate thousands of tokens per sample |

## Role in DeepSeek-R1

GRPO is the RL algorithm behind both DeepSeek-R1-Zero and DeepSeek-R1. It enables large-scale RL on reasoning tasks using only:

- Accuracy rewards (is the final answer correct?)
- Format rewards (is the output structured correctly?)

No neural reward model is needed, which avoids the reward-hacking problems that DeepSeek observed with learned reward models at scale.

## Limitations

- Requires tasks with reliable, cheap reward signals (math, code, formal logic)
- Group size and reward variance affect training stability
- Less suited to open-ended domains where correctness is hard to verify automatically

## Relationship

- GRPO is an alternative to PPO, the algorithm used in [[rlhf|RLHF]] and [[instructgpt|InstructGPT]].
- It pairs naturally with [[rule-based-reward|rule-based rewards]] for training [[reasoning-model|reasoning models]].
- It was introduced in DeepSeekMath and popularized by [[deepseek-r1|DeepSeek-R1]].
- In [[ai-agentic-programming|AI agentic programming]], GRPO-style RL could apply to any domain with cheap verifiers, such as unit-test pass/fail in code generation.
