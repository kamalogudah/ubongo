# GPT-3 (Generative Pre-trained Transformer 3)

**Source:** *Language Models are Few-Shot Learners* — Brown et al., 2020; *Language Models are Unsupervised Multitask Learners* — Radford et al., 2019

GPT-3 is a 175 billion parameter autoregressive language model that demonstrates strong [[in-context-learning]] abilities. It is trained on a mixture of Common Crawl, WebText2, Books, and Wikipedia, using the same decoder-only [[Transformer]] architecture as GPT-2 but scaled dramatically.

## Lineage: From GPT to GPT-3

The GPT family traces a progression from unsupervised pre-training to zero-shot / few-shot task transfer:

| Model | Year | Size | Key idea |
|---|---|---|---|
| **GPT-1** (Radford et al., 2018) | 2018 | 117M params | Generative pre-training on unlabeled text, then task-specific supervised fine-tuning |
| **GPT-2** (Radford et al., 2019) | 2019 | 1.5B params | Same architecture scaled up; zero-shot task transfer without fine-tuning on WebText |
| **GPT-3** (Brown et al., 2020) | 2020 | 175B params | Few-shot in-context learning; no gradient updates for downstream tasks |

GPT-1 introduced the "generative pre-training + discriminative fine-tuning" recipe: pre-train a Transformer decoder on a large unlabeled corpus, then fine-tune on each downstream task with a thin task-specific layer. GPT-2 showed that at sufficient scale the same model could perform many tasks in a zero-shot setting simply by conditioning on a natural language prompt. GPT-3 extended this to few-shot learning, where a small number of examples in the prompt is enough to adapt the model.

## Architecture

- Decoder-only [[Transformer]] with 96 layers, d_model=12288, 96 attention heads
- Alternating dense and locally banded sparse attention patterns (Sparse Transformer)
- Context window of 2048 tokens
- Trained on 300 billion tokens across 8 model sizes (125M to 175B)

## Evaluation Settings

- **Few-shot:** K demonstrations (10–100) in context, no weight updates
- **One-shot:** One demonstration + natural language instruction
- **Zero-shot:** Natural language instruction only
- No fine-tuning is performed — all learning happens via [[in-context-learning]]

## Key Results

- LAMBADA: 86.4% accuracy (new SOTA, +18% over previous)
- TriviaQA: 71.2% few-shot (competitive with fine-tuned open-domain systems)
- Translation: few-shot GPT-3 outperforms prior unsupervised NMT
- Human evaluators struggled to distinguish GPT-3 news articles from human-written ones
- Struggles on NLI (ANLI), reading comprehension (RACE, QuAC), and some commonsense tasks

## Contributions to the Field

- Demonstrated that [[scaling-laws]] continue to hold at 175B parameters
- Popularized [[in-context-learning]] as an alternative to fine-tuning
- Built on the generative pre-training paradigm introduced by GPT-1 and the zero-shot transfer demonstrated by GPT-2
- Raised concerns about data contamination, bias, and societal impact discussed in detail by the [[foundation-models]] report
- Directly motivated [[alignment]] research in [[InstructGPT]] (RLHF), which showed that a 1.3B aligned model can outperform 175B GPT-3 on user preference
- GPT-2's WebText dataset (curated outbound links from Reddit with ≥3 karma) was an early example of using quality-filtered web data for language modeling
