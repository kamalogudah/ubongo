# Chain-of-Thought Reasoning

**Source:** DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948v1 [cs.CL], 22 Jan 2025.

Chain-of-thought (CoT) reasoning is a method in which a language model generates an explicit step-by-step reasoning trace before producing its final answer. The trace breaks a complex problem into intermediate steps, making the model's reasoning visible and often more accurate.

## Two Flavors of CoT

| Flavor | Description | Example |
|---|---|---|
| **Prompted CoT** | User asks the model to "think step by step" in the prompt | Standard few-shot or zero-shot CoT prompting |
| **Emergent internal CoT** | Model is trained via RL to produce a long reasoning trace inside special tokens | DeepSeek-R1's `<think>` ... `</think>` block |

Prompted CoT is a prompt-engineering technique; emergent internal CoT is a training-time behavior that becomes the defining feature of reasoning models.

## Why CoT Helps

- **Decomposition:** Complex problems are broken into smaller, manageable steps.
- **Self-correction:** The model can spot errors in intermediate steps and revise them.
- **Verifiability:** Humans or external systems can inspect the reasoning trace.
- **More compute per answer:** Generating more tokens allows more computation on the problem.

## Emergent CoT in DeepSeek-R1-Zero

DeepSeek-R1-Zero was not trained on human-written CoT examples. It learned to generate long reasoning traces purely from RL rewards for correctness and format. During training, the model spontaneously developed:

- Extended multi-step derivations
- Self-verification of intermediate results
- Reflection and backtracking (the "aha moment")
- Exploration of alternative approaches

This suggests that CoT is not merely a prompting trick but a natural response to optimization pressure on hard reasoning tasks.

## Format and Readability

Early RL-only traces were hard to read and mixed languages. DeepSeek-R1 improves this by using cold-start data with a structured format:

```
|special_token|<reasoning_process>|special_token|<summary>
```

The reasoning process contains the CoT; the summary provides a user-readable final answer.

## CoT and Verification

A CoT trace is a verifiable artifact: one can check whether each step follows from the previous one. However, it is not a formal proof. Models can produce plausible-sounding but incorrect intermediate steps. Structured verification methods such as [[semi-formal-reasoning|semi-formal reasoning]] can be layered on top of CoT to increase confidence.

## Relationship

- CoT is the internal representation used by [[reasoning-model|reasoning models]] during [[test-time-scaling|test-time scaling]].
- It is one of the structured prompting techniques used in [[ai-agentic-programming|AI agentic programming]], alongside [[react-pattern|ReAct]] and scratchpad reasoning.
- [[prompt-engineering|Prompt engineering]] for reasoning models changes when CoT is internal: few-shot examples can interfere, and zero-shot direct prompts work better.
- CoT traces are a form of model-generated [[context-engineering|context]]: they hold intermediate state that the model attends to while solving the problem.
