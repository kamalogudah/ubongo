# Wiki Compilation Log

This log records the sources compiled into the wiki and the entity pages produced or updated from each compilation.

## 2026-07-27 — Foundational Generative and Multimodal Models Added

**Sources:** Compiled from the following PDFs added alongside DeepSeek-2025.pdf:

- Hinton, G., Vinyals, O., & Dean, J. (2015). *Distilling the Knowledge in a Neural Network.* arXiv:1503.02531v1.
- Isola, P., Zhu, J-Y., Zhou, T., & Efros, A. A. (2017). *Image-to-Image Translation with Conditional Adversarial Networks.* arXiv:1611.07004.
- Radford, A., Narasimhan, K., Salimans, T., & Sutskever, I. (2018). *Improving Language Understanding by Generative Pre-Training.* OpenAI (GPT-1).
- Devlin, J., Chang, M-W., Lee, K., & Toutanova, K. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.* arXiv:1810.04805.
- Mildenhall, B., et al. (2020). *NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis.* arXiv:2003.08934.
- Senior, A. W., et al. (2020). *Improved protein structure prediction using potentials from deep learning.* Nature 577, 706–710 (AlphaFold).
- Radford, A., et al. (2021). *Learning Transferable Visual Models From Natural Language Supervision.* arXiv:2103.00020 (CLIP).
- Rombach, R., et al. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models.* arXiv:2112.10752 (Stable Diffusion).
- Ouyang, L., et al. (2022). *Training language models to follow instructions with human feedback.* arXiv:2203.02155 (InstructGPT).

**New entity pages:**
- [[generative-adversarial-network]]
- [[image-to-image-translation]]
- [[convolutional-neural-network]]
- [[transfer-learning]]
- [[zero-shot-learning]]
- [[neural-radiance-field]]
- [[alphafold]]
- [[clip]]
- [[contrastive-learning]]
- [[multimodal-learning]]
- [[self-supervised-learning]]
- [[latent-diffusion-model]]
- [[diffusion-model]]
- [[variational-autoencoder]]

**Updated entity pages:**
- [[gpt-3]] — added GPT-1/GPT-2 lineage and generative pre-training history
- [[bert]] — added contrast with GPT-1 and transfer-learning framing
- [[transformer]] — added vision and multimodal extensions (CLIP, ViT, Stable Diffusion)
- [[emergence]] — added zero-shot transfer, multimodal concept learning, and protein structure intuition
- [[scaling-laws]] — added vision and multimodal scaling entries (CLIP, Stable Diffusion, AlphaFold)
- [[foundation-models]] — added CLIP, Stable Diffusion, and AlphaFold as foundation-model examples
- [[knowledge-distillation]] — added Hinton's original soft-target formulation, softmax temperature, and specialist ensembles

**Updated index:** [[_index]] — added "Foundational Generative and Multimodal Models (2015–2022)" source table, new entity-page section, and tensions section.

## 2026-07-27 — DeepSeek-R1 Added

**Source:** DeepSeek-AI (2025). *DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning.* arXiv:2501.12948v1 [cs.CL], 22 Jan 2025. Compiled from `raw/DeepSeek-2025.pdf`.

**New entity pages:**
- [[reasoning-model]]
- [[deepseek-r1]]
- [[test-time-scaling]]
- [[chain-of-thought]]
- [[grpo]]
- [[knowledge-distillation]]
- [[rule-based-reward]]

**Updated entity pages:**
- [[alignment]] — added rule-based RL alignment, reasoning-model alignment, and the safety-vs-factual-helpfulness tradeoff observed in Chinese SimpleQA
- [[rlhf]] — contrasted with rule-based RL; added GRPO vs PPO and human-feedback scalability limitations
- [[instructgpt]] — contrasted SFT-first pipeline with DeepSeek-R1-Zero's pure RL
- [[scaling-laws]] — added test-time scaling as a new dimension
- [[ai-agentic-programming]] — added reasoning models as key enablers and the zero-shot prompting convention
- [[swe-agents]] — added DeepSeek-R1 SWE-Bench Verified results
- [[semi-formal-reasoning]] — connected to reasoning models and internal chain-of-thought traces
- [[foundation-models]] — added distillation from DeepSeek-R1 to small dense models
- [[emergence]] — added self-verification, reflection, and the "aha moment" from RL
- [[transformer]] — noted reasoning models build on the same architecture with RL-driven behavior
- [[prompt-engineering]] — added that few-shot prompting degrades reasoning models
- [[temperature]] — added non-zero temperatures for reasoning-model exploration
- [[context-engineering]] — added reasoning-trace context management

**Updated index:** [[_index]] — added DeepSeek-R1 source entry, new Reasoning Models (2025) section, and new tensions section.

## Earlier Compilations (Historical Summary)

The wiki was previously compiled from the following source groups. Dates reflect the source publication or practitioner article date; compilation into the wiki occurred before this log was started.

- **Turing papers (1948–1951):** "Intelligent Machinery", "Computing Machinery and Intelligence", "Can Digital Computers Think?" — produced [[turing-test]], [[learning-machines]].
- **Foundational NLP papers (2017–2022):** *Attention Is All You Need*, BERT, *Language Models are Few-Shot Learners*, *On the Opportunities and Risks of Foundation Models*, *Training language models to follow instructions with human feedback* — produced [[transformer]], [[self-attention]], [[multi-head-attention]], [[positional-encoding]], [[bert]], [[masked-language-modeling]], [[next-sentence-prediction]], [[gpt-3]], [[in-context-learning]], [[scaling-laws]], [[foundation-models]], [[emergence]], [[homogenization]], [[alignment]], [[rlhf]], [[instructgpt]].
- **Fernandez — *Patterns of Application Development Using AI* (2024):** — produced [[latent-space]], [[narrow-the-path]], [[rag]], [[compound-ai-systems]], [[multitude-of-workers]], [[tool-use]], [[temperature]], [[agentic-design-patterns]] (later merged with Gulli).
- **IBM Think ML fundamentals (2026-06-24):** — produced [[artificial-intelligence]], [[machine-learning]], [[supervised-learning]], [[vector-embedding]], [[dimensionality-reduction]], [[feature-engineering]], [[bias-variance-tradeoff]], [[bayesian-statistics]], [[pca]], [[svd]], [[lda]], [[synthetic-data]], [[uncertainty-quantification]], [[data-leakage]], [[class-imbalance]].
- **Loop Engineering practitioner sources (2026-06-07 to 2026-06-11):** — produced [[loop-engineering]], [[agent-harness]], [[sub-agents]], [[verifiable-goal]], [[prompt-engineering]], [[context-engineering]], [[intent-debt]].
- **Software engineering agents research (2026):** SWE-Master, GLM-5, Configuring Agentic AI Coding Tools, Agentic Code Reasoning — updated [[ai-agentic-programming]], [[swe-agents]], [[semi-formal-reasoning]], [[context-engineering]], [[agent-harness]], [[sub-agents]], [[guardrails]].
- **Agent architecture practitioner guides (2025–2026):** OpenAI Practical Guide, Anthropic Building Effective AI Agents, Anthropic 2026 Trends Report, Gulli *Agentic Design Patterns*, Lau lecture — updated [[guardrails]], [[sub-agents]], [[agent-harness]], [[context-engineering]], [[ai-agentic-programming]], [[loop-engineering]], [[agentic-design-patterns]].

## Log Notes

- Each compilation entry lists new pages first, then updated pages.
- The [[_index]] is updated whenever the source table or entity-page list changes.
- Contradictions and tensions are captured in [[_index]] rather than in this log.
