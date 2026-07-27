# Reasoning Model

**Source:** DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948v1 [cs.CL], 22 Jan 2025; OpenAI (2024). o1 series.

A reasoning model is a large language model trained or configured to solve complex problems by generating an extended internal chain-of-thought before producing a final answer. Rather than emitting the next token immediately, the model "thinks" for hundreds or thousands of tokens — exploring, backtracking, verifying, and summarizing — which improves performance on mathematics, coding, logic, and scientific reasoning.

## Core Idea

Standard LLMs answer in one forward pass. Reasoning models allocate additional compute at inference time by generating a long reasoning trace, often enclosed in special tokens such as `<think>` ... `</think>`. The final summary is then derived from that trace. The extra computation is the key capability: harder problems get more thinking time.

## How Reasoning Models Are Built

Two main training paradigms have emerged:

| Paradigm | Mechanism | Example |
|---|---|---|
| **SFT + RLHF on reasoning data** | Supervised fine-tuning on human or synthetic chain-of-thought examples, followed by preference alignment | Early o1-style approaches |
| **Pure RL on verifiable tasks** | Reinforcement learning directly on the base model using rule-based correctness rewards | DeepSeek-R1-Zero |
| **Cold-start + multi-stage RL** | Small high-quality CoT dataset bootstraps RL, then rejection sampling and preference RL refine the model | DeepSeek-R1 |

DeepSeek-R1 shows that pure RL can elicit reasoning behavior without any supervised reasoning data, though a small cold-start dataset improves readability and convergence.

## Emergent Behaviors

During RL training, reasoning models can spontaneously develop:

- **Self-verification:** checking intermediate results
- **Reflection:** revisiting and correcting earlier steps
- **Alternative exploration:** trying multiple solution paths
- **Long chain-of-thought:** generating thousands of reasoning tokens

DeepSeek-R1-Zero's "aha moment" is a concrete example: an intermediate checkpoint learned to flag its own mistake mid-trace and restart the reasoning.

## Tradeoffs

| Advantage | Disadvantage |
|---|---|
| Much higher accuracy on hard reasoning benchmarks | Higher latency and token cost per query |
| Self-correcting behavior reduces some error modes | Reasoning traces can be unreadable or mix languages |
| Strong performance on math, code, and science | General capabilities (function calling, multi-turn, JSON) may lag base models |
| Improved factual QA on some benchmarks | Few-shot prompting often degrades performance |

## Prompting Conventions

Reasoning models break standard prompt-engineering assumptions:

- **Zero-shot direct prompts work best.** Few-shot examples often hurt performance.
- **Specify output format clearly**, but do not inject worked solutions.
- **Use non-zero temperature** (e.g., 0.6) when sampling multiple reasoning paths for pass@k evaluation.

## Evaluation

Reasoning models are typically evaluated on:

- **AIME** (American Invitational Mathematics Examination)
- **MATH-500**
- **GPQA Diamond** (graduate-level science)
- **LiveCodeBench / Codeforces** (competitive programming)
- **SWE-Bench Verified** (software engineering)

Metrics include pass@1 (single sample), cons@64 (majority vote over 64 samples), and percentile ratings on code-competition platforms.

## Relationship

- Reasoning models are built on top of [[transformer|Transformer]] architectures and [[foundation-models|foundation models]] such as DeepSeek-V3 or GPT-4o.
- They rely on [[test-time-scaling|test-time scaling]]: performance improves with the amount of inference-time computation.
- The internal trace is a form of [[chain-of-thought|chain-of-thought reasoning]].
- Training can use [[rlhf|RLHF]] or rule-based RL; DeepSeek-R1 uses [[grpo|GRPO]] with [[rule-based-reward|rule-based rewards]].
- [[knowledge-distillation|Distillation]] transfers reasoning patterns from large reasoning models to smaller deployable models.
- In [[ai-agentic-programming|AI agentic programming]], reasoning models improve long-horizon planning and debugging, though they require different context-management strategies.
