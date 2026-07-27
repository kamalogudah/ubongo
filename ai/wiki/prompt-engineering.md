# Prompt Engineering

**Source:** Osmani, A. (2026-06-07). *Loop Engineering*. addyosmani.com; Bouchard, L-F. (2026-06-11). *Loop Engineering Explained*. louisbouchard.ai; Kondrashov, A. (2026-06-10). *What Is Loop Engineering? AI Feedback Loops*. kilo.ai; Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub.

Prompt engineering is the practice of crafting, structuring, and refining the text input given to a language model in order to improve the quality of its single-shot response. It treats the model as a one-turn oracle: the better the question, the better the answer.

## Mechanism

The prompter writes an instruction (and optionally examples or context), sends it to the model, reads the output, and — if unsatisfied — writes a revised prompt. Each exchange is independent. The model has no memory of prior turns unless they are re-inserted into the new prompt.

## Place in the Paradigm Stack

Prompt engineering was the dominant human–AI collaboration model from roughly 2022–2024, corresponding to the period of [[in-context-learning]] and [[instructgpt]]-style instruction following. It was subsequently extended by successive layers:

| Paradigm | What changed |
|---|---|
| **Prompt engineering** | Shape a single input for the best first answer |
| Context engineering | Manage what the model can see across a session |
| [[agent-harness]] engineering | Build the environment a single agent runs inside |
| [[loop-engineering]] | Design the recurring system that does the prompting automatically |

## Limitations

Prompt engineering has a ceiling for tasks that are inherently iterative:

- Multi-step tasks where the right path is unknown upfront require feedback from intermediate results.
- Runtime errors, failing tests, or environment-specific issues can only be observed *after* the model has acted — there is no mechanism to feed that back in a single-shot workflow.
- The human remains the bottleneck: they read output, decide the next prompt, type it, repeat. This is "babysitting the exact process you wanted to offload" (Bouchard).

## Relationship to Other Concepts

Prompt engineering is not deprecated by [[loop-engineering]] — it remains the right tool for one-off, well-scoped tasks. The shift is in *leverage*: for repeatable, verifiable workflows the leverage point has moved from the quality of a single prompt to the design of the system that issues prompts.

Inside a loop, prompts are still written — they become components of skills and automation templates rather than one-off human-authored inputs.

Prompt engineering maps onto the early form of [[in-context-learning]] demonstrations: both assume the model can be steered entirely through input text, and both run into the same ceiling when the task requires real-world feedback signals.

## Fernandez's Practitioner Framework (2024)

Fernandez situates prompt engineering as the first and always-active [[narrow-the-path|narrowing mechanism]], operating before and alongside [[rag|RAG]] and fine-tuning.

### Building Blocks of Effective Prompts

Every prompt is assembled from five elements:

| Element | Purpose |
|---|---|
| **Instructions** | Clear directives — what the model should do |
| **Context** | Background on audience, scope, tone, constraints, and output schema |
| **Examples** | Demonstrations of desired output format or quality (one-shot / few-shot) |
| **Input Formatting** | Markdown structure, line breaks, and emphasis to make relationships between prompt parts legible to both human and model |
| **Output Formatting** | Directives on length, structure, headings, or output templates |

### Zero-Shot, One-Shot, Few-Shot

The choice of how many examples to include is a core prompt engineering decision:

- **Zero-shot:** No examples. Best when the task is simple, well-known to the model, or when you want to measure the model's baseline capability. Risk: unpredictable for complex or novel output formats.
- **One-shot:** A single example that demonstrates the output pattern. Resolves most format ambiguity; worth adding even when zero-shot "mostly works."
- **Few-shot:** 2–10 examples covering variations and edge cases. Best for complex, nuanced tasks or tasks requiring a specific domain style. Fernandez warns: *a bad example is just a waste of tokens at best, and ruinous at worst.*

### The Art of Vagueness

Counter-intuitively, deliberately vague prompts sometimes outperform over-specified ones. LLMs have a vast generalization capability; allowing them to reason from intent rather than following an exhaustive checklist leverages this strength. Guidelines:

1. Focus on the desired *outcome*, not every step of the process
2. Provide relevant context and constraints, but avoid over-specifying
3. Leverage the model's existing knowledge by referring to named concepts rather than re-explaining them
4. Allow room for inference based on context
5. Iterate based on observed outputs

### Anthropomorphism in Prompt Design

Fernandez argues that framing prompts as if speaking to a knowledgeable human — using "you" language, giving the model a persona, describing its role — is not a crutch but a deliberate design choice. This approach reduces cognitive load by leveraging humans' innate understanding of communication, allows complex behavioral expectations to be expressed naturally, and improves output quality because instruct-tuned models are trained on human-generated instruction-following data.

### Separating Instructions from Data

A crucial security and reliability principle: LLMs lack the formal instruction/data separation of traditional computing. Instructions embedded in user-provided data can override intended behavior (prompt injection). Mitigation techniques:

- Markup-style tagging: wrap data in `<Documents>` tags and instructions in `<Instruction>` tags
- Input validation and sanitization
- Principle of least privilege: limit what the model can access and act on

### Reasoning Models Break the Few-Shot Convention

DeepSeek-R1 (DeepSeek-AI, 2025) exhibits a counter-intuitive prompting property: **few-shot prompting consistently degrades its performance**. Reasoning models appear to perform best with a direct, zero-shot problem description and a clear output-format instruction, not with worked examples. This contradicts standard prompt-engineering guidance for non-reasoning models, where one-shot and few-shot examples usually improve reliability.

Recommended pattern for reasoning models:
- Zero-shot: describe the problem directly
- Specify the output format explicitly
- Avoid injecting example solutions into the prompt

This suggests the prompt-engineering playbook is model-class dependent: techniques optimized for instruction-tuned LLMs do not automatically transfer to reasoning models.

### Prompt Distillation

Prompt Distillation uses an LLM to assist in creating, refining, and compressing prompts. The process:

1. **Initial generation** — describe the task goal; let the LLM draft the prompt
2. **Refinement** — iterate with context, constraints, and feedback until the prompt captures the intent
3. **Compression** — instruct the model to compress the prompt to the minimum tokens needed to convey the same meaning to an LLM (not to a human reader) — this saves significant cost at scale

Distillation is distinct from prompt engineering in that the LLM participates in writing its own instructions, enabling faster convergence on effective prompts.

## Relationship to Other Concepts

- Prompt engineering is not deprecated by [[loop-engineering]] — it remains the right tool for one-off, well-scoped tasks. The shift is in *leverage*: for repeatable, verifiable workflows the leverage point has moved from the quality of a single prompt to the design of the system that issues prompts.
- Inside a loop, prompts are still written — they become components of skills and automation templates rather than one-off human-authored inputs.
- Prompt engineering maps onto the early form of [[in-context-learning]] demonstrations: both assume the model can be steered entirely through input text, and both run into the same ceiling when the task requires real-world feedback signals.
- [[reasoning-model|Reasoning models]] require a different prompt engineering style: zero-shot direct prompts outperform few-shot examples, and the chain-of-thought is internal rather than explicitly elicited.
