# Alignment

**Source:** *Training language models to follow instructions with human feedback* — Ouyang et al., 2022; also discussed in *On the Opportunities and Risks of Foundation Models* — Bommasani et al., 2021

Alignment refers to training AI systems to act in accordance with human intentions. In the context of language models, it means the model should be **helpful, honest, and harmless** (Askell et al., 2021).

## The Misalignment Problem

Large language models like [[GPT-3]] are trained on a next-token prediction objective (predict the next word on webpages). This objective differs from "follow the user's instructions helpfully and safely." As a result, [[GPT-3]] can:
- Make up facts (hallucinate)
- Generate biased or toxic output
- Fail to follow user instructions
- Produce untruthful or misleading information

## The Alignment Framework: HHH

| Dimension | Meaning |
|---|---|
| Helpful | Follows instructions, infers user intent |
| Honest | Outputs are truthful; doesn't fabricate information |
| Harmless | Outputs don't cause physical, psychological, or social harm |

## Solutions

- **[[RLHF]] (Reinforcement Learning from Human Feedback):** Fine-tune on human preferences — used in [[InstructGPT]]
- **Instruction tuning:** Fine-tune on diverse instruction-following datasets (FLAN, T0)
- **Constitutional AI / rule-based approaches**

## The Alignment Tax

Alignment can reduce performance on standard NLP benchmarks. [[InstructGPT]] mitigated this by mixing pretraining gradients with RLHF updates (PPO-ptx), showing it's possible to align without sacrificing too much capability.

## Reasoning-Model Alignment: RL with Verifiable Rewards

DeepSeek-R1 (DeepSeek-AI, 2025) demonstrates a different alignment path for reasoning models. Instead of learning from human preference rankings, the model is trained with large-scale reinforcement learning using **rule-based rewards**: an accuracy reward that checks whether the final answer is correct, and a format reward that enforces a `<think>` / `<answer>` structure. The reward signal comes from verifiable problem domains (math, code, logic) rather than human judgments.

This produces an "alignment" in the sense that the model becomes better at following the intended reasoning process, but the values being aligned are correctness and structural fidelity rather than broad human preferences. DeepSeek-R1 therefore adds a second RL stage that reintroduces human-preference alignment: reward models score helpfulness on the final summary and harmlessness on the full response, including the reasoning trace. The result is a tension between:

- **Reasoning RL** — maximizes correctness via rule-based, verifiable rewards
- **Preference RL** — maximizes helpfulness and harmlessness via learned reward models

The paper notes a concrete alignment tax: after the harmlessness RL stage, DeepSeek-R1 refuses more Chinese factual queries, dropping accuracy on Chinese SimpleQA from a projected >70% to 63.7%. Safety alignment improved refusal behavior but measurably degraded factual helpfulness on that benchmark.

## Agentic Safety (Extended Alignment Problem)

When models act as autonomous agents — invoking tools, modifying codebases, committing changes — alignment takes on new dimensions beyond output quality (Wang et al., 2025, arXiv:2508.11126):

- **Irreversible actions:** An agent that deletes files, pushes code, or calls external APIs can cause harm that a chatbot response cannot.
- **Attack surface:** Malicious prompts, poisoned APIs, or compromised toolchains can redirect agent behaviour without the human noticing.
- **Propagating unsafe patterns:** Agents trained on large codebases may reproduce insecure code patterns, leaked credentials, or biased logic at scale.
- **Explainability:** Users need to understand why an agent made a change — audit trails, confidence signals, and undo mechanisms become safety requirements.

The research direction is to ground agent behaviour in more structured forms of intent: constraints, test cases, or high-level goals that are easier to verify than natural language prompts. This is the agentic analogue of the HHH (Helpful, Honest, Harmless) framing — except the stakes of each action are higher when the agent can act autonomously across an extended session.

## Guardrails as Runtime Alignment Enforcement

Training-time alignment (RLHF, instruction tuning) produces a model that is generally helpful and safe, but it cannot anticipate deployment-specific constraints — brand policies, PII rules, domain-specific forbidden actions. **[[Guardrails]]** are the inference-time complement: independent safety constraints that enforce deployment policy without retraining.

The distinction matters in agentic settings: a model may be well-aligned in general yet act incorrectly in a specific deployment context (e.g., initiating a large refund because a prompt injection bypassed intent detection). Layered guardrails — relevance classifiers, safety classifiers, PII filters, tool safeguards — provide defense in depth beyond what training alignment alone can achieve.

The relationship is thus:
- **Alignment** = training-time shaping of the model's general values and dispositions
- **Guardrails** = inference-time enforcement of deployment-specific constraints

Both are necessary. Neither is sufficient alone. (OpenAI, 2025; Gulli, 2025)

## Relationship

Alignment is the core problem that [[InstructGPT]] solves using [[RLHF]]. It is a response to the risks of [[emergence]] and [[homogenization]] identified in the [[foundation-models]] report. The need for alignment grows with model scale as [[scaling-laws]] drive increasingly capable but potentially misaligned systems. In the agentic setting studied by [[ai-agentic-programming]] research, alignment extends from model outputs to autonomous multi-step actions — a qualitatively harder problem than aligning a single response.

DeepSeek-R1 extends the alignment discussion to [[reasoning-model|reasoning models]]: rule-based rewards can align reasoning behavior without human feedback, but preference-based RL is still needed for helpfulness and harmlessness. This creates a layered alignment picture — correctness, format, language consistency, helpfulness, and harmlessness each require distinct reward signals.
