# Narrow The Path

**Source:** Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub. Chapter 1.

Narrow The Path is the overarching design philosophy of Fernandez's *Patterns of Application Development Using AI*: to build effective AI-powered applications, developers must actively constrain the model's generative behavior toward the specific task at hand, rather than letting the model roam the full breadth of its [[latent-space|latent space]].

> "The key to building reliable AI components is not to unleash the full power of the model but to narrow the path it takes through the latent space to focus specifically on the needs of your application." — Fernandez, 2024

## The Problem: Two Sources of Noise

Without deliberate narrowing, two problems degrade LLM output quality in production:

**Information overload:** Language models are trained on vast, diverse corpora. This breadth is a strength for general-purpose chatbots but a liability for focused applications. A model answering a legal document question may surface its knowledge of creative writing, news articles, and pop culture when only the relevant statutes matter.

**Contextual ambiguity:** Words and concepts occupy multiple neighborhoods in the [[latent-space|latent space]]. Without explicit context, the model may navigate to the wrong neighborhood — "Python" (programming language vs. snake), "model" (AI model vs. fashion model vs. scientific model), "transaction" (financial vs. database).

## Three Narrowing Mechanisms

| Mechanism | When to use | Effect |
|---|---|---|
| **[[prompt-engineering\|Prompt engineering]]** | Always — the baseline | Shapes how the model traverses the latent space via instructions, examples, context, and formatting constraints |
| **[[rag\|RAG]]** | When up-to-date, domain-specific, or proprietary knowledge is needed | Injects retrieved facts into the context window, anchoring the model in verified knowledge rather than training data |
| **Fine-tuning** | Only for highly specialized domains with large curated datasets | Reshapes the model weights themselves; high cost, high maintenance; Fernandez argues most developers don't need it |

Fernandez's strong position is that the combination of prompt engineering and RAG is sufficient for the vast majority of production AI applications — fine-tuning is the exception, not the rule.

## Temperature as Narrowing Control

[[Temperature]] is the primary hyperparameter for narrowing at inference time. It controls the model's willingness to deviate from the highest-probability path:

- **Temperature → 0:** Deterministic. The model always follows the most likely next token. Maximally focused.
- **Temperature → 1:** Stochastic. The model samples from a broader distribution. More creative, less reliable.

For most [[compound-ai-systems|AI components in a compound system]], Fernandez recommends near-0 temperature. Creative generation tasks are the exception.

Other hyperparameters supplement temperature: **Top-P** (nucleus sampling), **Top-K** (vocabulary restriction), **frequency/presence penalties** (repetition suppression), and **max length** (output truncation).

## Instruct-tuned vs. Raw Models

The choice of model type is itself a narrowing decision:

- **Instruct-tuned models** (GPT-4, Claude) follow instructions reliably, understand conversation turn-taking, and are appropriate for most production use cases. Their narrowing via fine-tuning on instruction-following datasets makes them easier to direct.
- **Raw (base) models** generate text by completion — they will attempt to continue whatever pattern they see, including reproducing the input format. Expert prompt engineering and careful parameter tuning are required to extract focused, reliable output.

Fernandez recommends instruct-tuned models for production unless the application specifically requires the creative flexibility of base model completion.

## Relationship

- Narrow The Path is the organizing concept that connects [[latent-space]], [[rag]], [[prompt-engineering]], and [[compound-ai-systems]] in Fernandez's framework.
- The concept maps closely onto [[context-engineering]] (Galster et al., 2026) — both are about controlling what information the model sees and how it reasons. Fernandez focuses on the model-level narrowing problem; Galster et al. focus on the infrastructure for managing that context across multi-agent sessions.
- The problem of contextual ambiguity that Narrow The Path addresses is structurally related to the [[alignment]] problem: a model that can't be reliably steered to the correct context is a model whose behavior is difficult to align with application intent.
