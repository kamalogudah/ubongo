# Homogenization

**Source:** *On the Opportunities and Risks of Foundation Models* — Bommasani et al., 2021

Homogenization is the consolidation of AI methodologies around a small number of [[foundation-models]], architectures, and approaches. It represents a trend where instead of building task-specific systems, most practitioners adapt the same base models.

## Levels of Homogenization

| Era | What Homogenizes | Example |
|---|---|---|
| Machine Learning | Learning algorithms | Logistic regression across applications |
| Deep Learning | Model architectures | CNNs for vision, RNNs for text |
| Foundation Models | The model itself | GPT-3 adapted for hundreds of tasks |

## The Double-Edged Sword

**Leverage:** Improvements to a single foundation model immediately benefit thousands of downstream applications. Research effort is concentrated rather than fragmented.

**Single point of failure:** All adapted models inherit the same biases, security vulnerabilities, and failure modes of the base model. If GPT-3 encodes gender bias, every system built on it will too.

## Current Evidence

- Almost all state-of-the-art NLP results come from BERT-family or GPT-family models.
- Transformer-based architectures are now applied to text, images, speech, proteins, molecules, and reinforcement learning.
- Multimodal models (text + vision) further consolidate across research communities.

## Relationship

Homogenization interacts dangerously with [[emergence]] — we deploy poorly-understood models broadly because they work, creating systemic risk. [[alignment|Alignment]] techniques like those in [[InstructGPT]] aim to mitigate homogenization risks by steering model behavior.
