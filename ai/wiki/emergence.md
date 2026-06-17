# Emergence

**Source:** *On the Opportunities and Risks of Foundation Models* — Bommasani et al., 2021

In the context of [[foundation-models]], emergence refers to abilities that are implicitly induced by scale rather than explicitly constructed or trained for. These behaviors appear only when models reach sufficient size and were not anticipated by their designers.

## Examples

- **[[In-context-learning]]:** [[GPT-3]] can adapt to tasks from a few examples in the prompt, without any gradient updates. This ability was not present in smaller models and was not specifically trained for.
- **Arithmetic reasoning:** GPT-3 can perform multi-digit arithmetic despite no explicit training.
- **Translation:** Zero-shot translation emerges from multilingual training data.
- **Code generation:** Models trained primarily on natural language develop coding abilities.

## Why Emergence Matters

Emergence is simultaneously:
- **Exciting:** It suggests that continued scaling may unlock novel, useful capabilities.
- **Risky:** It creates uncertainty about what a model can and cannot do, making evaluation and safety testing difficult.
- **Hard to study:** Small models cannot reproduce the behavior, so research requires expensive large-scale training.

## Relationship

The [[Transformer]] architecture + [[scaling-laws]] + self-supervision create the conditions for emergence. [[alignment|Aligning]] emergent behaviors with human intent is a core challenge addressed by [[InstructGPT]]'s RLHF approach. The phenomenon is central to the [[foundation-models]] paradigm.
