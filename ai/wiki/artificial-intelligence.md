# Artificial Intelligence

**Sources:** Bergmann, D. (2026). *What is Machine Learning?* IBM Think. | Turing, A.M. (1950). *Computing Machinery and Intelligence.*

Artificial intelligence (AI) is the field of computer science concerned with building systems that exhibit cognitive capabilities — reasoning, learning, planning, perception, and language understanding — traditionally associated with human intelligence.

## Scope

AI is a broad umbrella. Its major subfields include:

| Subfield | Core task |
|---|---|
| **[[machine-learning]]** | Learning patterns from data to make predictions |
| **Natural Language Processing** | Understanding and generating human language |
| **Computer Vision** | Interpreting images and video |
| **Robotics** | Physical action in the world |
| **Planning / Search** | Finding optimal sequences of actions toward a goal |

Modern AI research is dominated by machine learning, specifically deep learning — neural networks trained on large datasets. The rise of [[foundation-models]] has collapsed several of these subfields into a single paradigm: train a large model on broad data, then adapt it to specific tasks.

## Narrow vs. General AI

All deployed AI systems are **narrow AI**: highly capable within a specific domain, brittle outside it. A [[supervised-learning]] model trained to detect fraud does not generalize to chess; an LLM that writes code does not perceive images (unless multi-modal). **Artificial General Intelligence (AGI)** — a system with human-level competence across all cognitive domains — remains an open research problem and is not deployed as of 2026.

## The Alignment Problem

Capable AI systems create a gap between what they are optimized to do and what their developers or users actually want. This is the [[alignment]] problem. Techniques like [[rlhf|RLHF]] attempt to close that gap through human feedback.

## Historical Benchmark

The [[turing-test]] (Turing, 1950) proposed that a machine could be considered intelligent if a human evaluator could not distinguish it from a human in free-form text conversation. It was the field's founding behavioral criterion, though modern AI research has largely moved past it as a primary benchmark.

## Relationship

- [[machine-learning]] — the primary technical paradigm driving modern AI.
- [[foundation-models]] — large-scale AI models that define the current capability frontier.
- [[alignment]] — the safety and values problem that emerges as AI systems become more capable.
- [[turing-test]] — historical behavioral benchmark for AI intelligence.
- [[rlhf]] — the leading technique for aligning AI behavior with human preferences.
