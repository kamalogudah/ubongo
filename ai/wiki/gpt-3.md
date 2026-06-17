# GPT-3 (Generative Pre-trained Transformer 3)

**Source:** *Language Models are Few-Shot Learners* — Brown et al., 2020

GPT-3 is a 175 billion parameter autoregressive language model that demonstrates strong [[in-context-learning]] abilities. It is trained on a mixture of Common Crawl, WebText2, Books, and Wikipedia, using the same decoder-only [[Transformer]] architecture as GPT-2 but scaled dramatically.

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
- Raised concerns about data contamination, bias, and societal impact discussed in detail by the [[foundation-models]] report
- Directly motivated [[alignment]] research in [[InstructGPT]] (RLHF), which showed that a 1.3B aligned model can outperform 175B GPT-3 on user preference
