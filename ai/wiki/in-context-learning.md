# In-Context Learning

**Source:** *Language Models are Few-Shot Learners* — Brown et al., 2020

In-context learning is a meta-learning paradigm where a language model adapts to a task purely through the input text, without any gradient updates or fine-tuning. The model is conditioned on a natural language instruction and/or demonstrations, then completes further instances by predicting what comes next.

## Mechanism

- During pre-training, the model implicitly develops a broad set of skills and pattern recognition abilities.
- At inference time, these abilities are activated by the context (prompt + examples).
- The process occurs entirely within the forward pass — no parameter updates.

## Comparison with Fine-tuning

| Aspect | In-Context Learning | Fine-tuning |
|---|---|---|
| Gradient updates | None | Full model update |
| Task-specific data | 0–100 examples | Thousands+ examples |
| Generalization | Broad but weaker | Narrow but stronger |
| Spurious correlations | Less risk | Higher risk |
| Computational cost | One forward pass | Full training run |

## Scale Dependence

A critical finding: in-context learning ability *emerges* with model scale. Small models show little benefit from more demonstrations; large models (especially [[GPT-3]]) improve dramatically. This is a key example of [[emergence]] in [[foundation-models]].

## Relationship to Other Papers

- Contrasts with [[BERT]]'s fine-tuning paradigm
- [[InstructGPT]] combines fine-tuning with human feedback to improve instruction following, while still enabling in-context adaptation
- The [[foundation-models]] report identifies in-context learning as a paradigm-defining emergent ability
