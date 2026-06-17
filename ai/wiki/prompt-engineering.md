# Prompt Engineering

**Source:** Osmani, A. (2026-06-07). *Loop Engineering*. addyosmani.com; Bouchard, L-F. (2026-06-11). *Loop Engineering Explained*. louisbouchard.ai; Kondrashov, A. (2026-06-10). *What Is Loop Engineering? AI Feedback Loops*. kilo.ai

Prompt engineering is the practice of crafting, structuring, and refining the text input given to a language model in order to improve the quality of its single-shot response. It treats the model as a one-turn oracle: the better the question, the better the answer.

## Mechanism

The prompter writes an instruction (and optionally examples or context), sends it to the model, reads the output, and — if unsatisfied — writes a revised prompt. Each exchange is independent. The model has no memory of prior turns unless they are re-inserted into the new prompt.

## Place in the Paradigm Stack

Prompt engineering was the dominant human–AI collaboration model from roughly 2022–2024, corresponding to the period of [[in-context-learning]] and [[instructgpt]]-style instruction following. It was subsequently extended by successive layers:

| Paradigm | What changed |
|---|---|
| **Prompt engineering** | Shape a single input for the best first answer |
| Context engineering | Manage what the model can see across a session |
| [[Agent-harness]] engineering | Build the environment a single agent runs inside |
| [[Loop engineering]] | Design the recurring system that does the prompting automatically |

## Limitations

Prompt engineering has a ceiling for tasks that are inherently iterative:

- Multi-step tasks where the right path is unknown upfront require feedback from intermediate results.
- Runtime errors, failing tests, or environment-specific issues can only be observed *after* the model has acted — there is no mechanism to feed that back in a single-shot workflow.
- The human remains the bottleneck: they read output, decide the next prompt, type it, repeat. This is "babysitting the exact process you wanted to offload" (Bouchard).

## Relationship to Other Concepts

Prompt engineering is not deprecated by [[loop-engineering]] — it remains the right tool for one-off, well-scoped tasks. The shift is in *leverage*: for repeatable, verifiable workflows the leverage point has moved from the quality of a single prompt to the design of the system that issues prompts.

Inside a loop, prompts are still written — they become components of skills and automation templates rather than one-off human-authored inputs.

Prompt engineering maps onto the early form of [[in-context-learning]] demonstrations: both assume the model can be steered entirely through input text, and both run into the same ceiling when the task requires real-world feedback signals.
