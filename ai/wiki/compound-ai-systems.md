# Compound AI Systems

**Source:** Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub. Introduction.

A compound AI system is an architecture that combines multiple interconnected AI components — each playing a specialized role — rather than routing all tasks through a single general-purpose model. The compound architecture separates retrieval, ranking, classification, generation, and tool execution into dedicated modules that can be independently optimized, scaled, and updated.

> "The power of Compound AI Systems lies not in any single component, but in the synergy between them." — Fernandez, 2024

## Motivation

Closed single-model systems (a single LLM responding to all queries) hit ceiling effects for applications requiring:
- Up-to-date or domain-specific knowledge not in the model's training data
- High factual precision with verifiable sourcing
- Cost efficiency across tasks of varying complexity
- Combinations of modalities (text, image, audio, code)

Compound systems address these by letting each component do what it does best, rather than forcing one model to do everything.

## Component Roles

| Role | Function | Example implementation |
|---|---|---|
| **Generator** | Produces text, code, or structured output from a prompt + context | GPT-4, Claude, Llama |
| **Retriever** | Fetches relevant documents or facts from external knowledge sources | Vector database + semantic search |
| **Ranker** | Reorders retrieved results by relevance to the query | Cross-encoder reranking model |
| **Classifier** | Categorizes inputs for routing or filtering | Small fast LLM or traditional ML model |
| **Tools & Agents** | Execute actions, call APIs, run code | Function calling, [[tool-use]] |

## Deployment Patterns

Fernandez identifies four common compound AI deployment patterns:

**Q&A System:** User query → Retriever → Generator → Answer. The simplest compound pattern. RAG implements this. Best for knowledge-intensive question answering where accuracy matters more than conversational flow.

**Multi-Agent (Agentic):** Orchestrating agent decomposes a goal and delegates to specialist agents. Each specialist may itself use retrieval, tools, or classifiers. Best for complex multi-step tasks requiring planning and diverse capabilities. See [[sub-agents]] for the architectural details.

**Conversational AI:** Turn-based dialogue with memory management. The system tracks conversation history, manages context window limits, and maintains coherent persona across many turns. Best for chatbots, copilots, and assistants with sustained user interaction.

**CoPilots:** AI embedded in a larger application workflow, triggering specific AI components at defined application points. The AI assists rather than drives — the user or application logic maintains overall control. Best for productivity tools where AI enhances but does not replace human decision-making.

## Contrast with Single-Model Systems

| | Single-model | Compound AI |
|---|---|---|
| **Knowledge** | Fixed at training time | Augmented at inference time via retrieval |
| **Cost** | Uniform per query | Can route cheap queries to cheap models |
| **Accuracy** | Relies on training data | Can ground in retrieved, verifiable sources |
| **Modularity** | None | Each component independently improvable |
| **Complexity** | Low | Higher — coordination, latency, error propagation |

## Relationship

- Compound AI systems are the architectural frame that contains [[rag]], [[tool-use]], [[multitude-of-workers]], and [[narrow-the-path]] — all of Fernandez's patterns operate within compound system architectures.
- The component roles (Generator, Retriever, Ranker, Classifier) map onto [[agentic-design-patterns]] (Gulli, 2025): Gulli's Routing pattern handles classification-based routing; Gulli's RAG pattern handles the Retriever+Ranker pipeline.
- [[sub-agents]] (Osmani, 2026; Anthropic, 2026) are the orchestration-side view of the same architecture: compound AI from the deployment architecture perspective; sub-agents from the coordination and verification perspective.
- The Multi-Agent deployment pattern in compound AI systems is the production form of what [[loop-engineering]] describes as the loop design problem: how do multiple agent components coordinate reliably over time.
