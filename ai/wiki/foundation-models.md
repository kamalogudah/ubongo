# Foundation Models

**Source:** *On the Opportunities and Risks of Foundation Models* — Bommasani et al., 2021 (Stanford CRFM)

A foundation model is any model trained on broad data (generally using self-supervision at scale) that can be adapted to a wide range of downstream tasks. The term emphasizes both the central importance and the incomplete character of these models — they are a foundation upon which task-specific systems are built.

## Defining Properties

- **Trained at scale** on broad, unlabeled data via self-supervision
- **Adaptable** to many downstream tasks (via fine-tuning, [[in-context-learning]], or prompting)
- **Incomplete** on their own — they require adaptation for specific use
- Examples: [[BERT]], [[GPT-3]], CLIP, DALL-E

## Two Central Concepts

### [[Emergence]]
Behavior that is implicitly induced by scale rather than explicitly constructed. Examples include [[in-context-learning]] in [[GPT-3]], which was neither trained for nor anticipated. Emergence is "both the source of scientific excitement and anxiety about unanticipated consequences."

### [[Homogenization]]
Consolidation of methodologies around a single model class. Almost all state-of-the-art NLP models are now adapted from one of a few foundation models. This provides leverage (improvements benefit everyone) but creates single points of failure (all systems inherit the same biases and defects).

## The Ecosystem

Foundation models exist within a pipeline from *data creation → data curation → training → adaptation → deployment*. Social impact depends on decisions made at every stage, not just the model itself. People occupy both ends — as the source of data and as recipients of benefits/harms.

## Key Concerns

- **Centralization:** Training occurs almost exclusively in industry due to compute requirements.
- **Loss of accessibility:** Academia cannot participate fully in foundation model research.
- **Hard to evaluate:** Emergent properties make it difficult to predict capabilities and failure modes.
- **Sociotechnical nature:** Requires interdisciplinary collaboration (CS, social science, ethics, law).

## Relationship to Other Papers

- Coins the term "foundation models" to describe the paradigm exemplified by [[BERT]] and [[GPT-3]]
- [[InstructGPT]] addresses the [[alignment]] problem within the foundation model ecosystem
- The [[Transformer]] architecture is the technological enabler of foundation models
