# Temperature

**Source:** Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub. Chapter: Narrow The Path.

Temperature is a scalar hyperparameter that controls the randomness of a language model's output during sampling. It shapes the probability distribution over the next token: low temperature concentrates probability on the most likely tokens; high temperature spreads probability across a broader set.

## Mechanics

Before sampling, the model produces **logits** — raw, unnormalized scores for each token in the vocabulary. Temperature T divides each logit before the softmax:

```
P(token_i) = softmax(logit_i / T)
```

- **T → 0:** Distribution collapses to a point mass on the highest-logit token. Equivalent to **greedy decoding** — always picks the single most likely next token. Maximally deterministic.
- **T = 1:** Raw model distribution — sample from the unmodified softmax output.
- **T > 1:** Flattens the distribution — raises the probability of lower-ranked tokens, making output more varied and less predictable.
- **T < 1 (but > 0):** Sharpens the distribution — top tokens become even more dominant.

## Application Guidance

Fernandez's rule for production AI components:

> "For most AI components in a compound system, temperature near 0 is correct. The goal is reliable navigation to the right answer, not creative exploration." — Fernandez, 2024

| Use case | Recommended temperature |
|---|---|
| Fact retrieval, code generation, structured output | Near 0 |
| Summarization, Q&A | 0.1–0.3 |
| Creative writing, brainstorming, variation | 0.7–1.0 |
| Diversity sampling, red-teaming | > 1.0 |
| Reasoning model test-time search | Non-zero (e.g., 0.6) to support exploration across reasoning paths |

For [[reasoning-model|reasoning models]], temperature serves a different purpose. DeepSeek-R1 is evaluated with temperature 0.6 and top-p 0.95 because the model needs to explore multiple reasoning paths; pass@1 is then averaged over several sampled responses. Low temperature would collapse the model to a single greedy reasoning trace and reduce the benefit of test-time scaling.

## Related Sampling Parameters

Temperature is one of several inference-time controls:

- **Top-P (nucleus sampling):** Sample only from the smallest set of tokens whose cumulative probability ≥ P. Cuts off the long tail of unlikely tokens.
- **Top-K:** Restrict sampling to the K most probable tokens.
- **Frequency/presence penalties:** Reduce probability of tokens that have already appeared, suppressing repetition.
- **Max length:** Hard cap on output token count.

## Relationship

- [[narrow-the-path]] — temperature is the primary inference-time narrowing control in Fernandez's framework; low temperature narrows the model to the most probable path through [[latent-space]].
- [[latent-space]] — temperature determines how tightly the model follows the highest-probability path through its latent representation.
- [[compound-ai-systems]] — different components in a compound system may need different temperatures (retriever at 0, creative synthesis at 0.7).
- [[guardrails]] — temperature interacts with safety: higher temperatures can increase the chance of constraint violations by raising the probability of unexpected tokens.
