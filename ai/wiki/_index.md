# Wiki Index

This wiki covers key concepts from foundational NLP papers and practitioner writing on AI agent workflows.

## Foundational AI Papers

| Paper | Year | Concepts |
|---|---|---|
| "Intelligent Machinery" — Turing, A. M. | 1948 | [[learning-machines]], [[turing-test]] |
| "Computing Machinery and Intelligence" — Turing, A. M. (*Mind* 49) | 1950 | [[turing-test]], [[learning-machines]] |
| "Can Digital Computers Think?" — Turing, A. M. (BBC Radio) | 1951 | [[turing-test]] |
| *Attention Is All You Need* (Vaswani et al.) | 2017 | [[transformer]], [[self-attention]], [[multi-head-attention]], [[positional-encoding]] |
| *BERT* (Devlin et al.) | 2019 | [[bert]], [[masked-language-modeling]], [[next-sentence-prediction]] |
| *Language Models are Few-Shot Learners* (Brown et al.) | 2020 | [[gpt-3]], [[in-context-learning]], [[scaling-laws]] |
| *On the Opportunities and Risks of Foundation Models* (Bommasani et al.) | 2021 | [[foundation-models]], [[emergence]], [[homogenization]] |
| *Training language models to follow instructions with human feedback* (Ouyang et al.) | 2022 | [[instructgpt]], [[rlhf]], [[alignment]] |
| *AI Agentic Programming: A Survey* — Wang et al. (arXiv:2508.11126v2) | 2025 | [[ai-agentic-programming]], [[react-pattern]], [[alignment]] |

## Practitioner Sources: AI Agent Workflows

| Source | Date | Concepts |
|---|---|---|
| Osmani, A. — *Loop Engineering* (addyosmani.com) | 2026-06-07 | [[loop-engineering]], [[agent-harness]], [[sub-agents]], [[verifiable-goal]] |
| Greyling, C. — *The Core of Loop Engineering* (cobusgreyling.medium.com) | 2026-06-09 | [[loop-engineering]], [[sub-agents]] |
| MindStudio Team — *What Is Loop Engineering?* (mindstudio.ai) | 2026-06-09 | [[loop-engineering]], [[react-pattern]], [[prompt-engineering]] |
| Kondrashov, A. — *What Is Loop Engineering? AI Feedback Loops* (kilo.ai) | 2026-06-10 | [[loop-engineering]], [[verifiable-goal]], [[react-pattern]] |
| Bouchard, L-F. — *Loop Engineering Explained* (louisbouchard.ai) | 2026-06-11 | [[loop-engineering]], [[prompt-engineering]], [[verifiable-goal]] |

## Research Sources: Software Engineering Agents (2026)

| Source | Date | Concepts |
|---|---|---|
| Song, Z. et al. — *SWE-Master* (arXiv:2602.03411v2, Renmin Univ./BOSS Zhipin) | 2026-02-24 | [[swe-agents]], [[react-pattern]], [[rlhf]], [[verifiable-goal]] |
| Zhipu AI / Tsinghua — *GLM-5* (arXiv:2602.15763v2) | 2026-02-24 | [[ai-agentic-programming]], [[scaling-laws]], [[alignment]] |
| Galster, M. et al. — *Configuring Agentic AI Coding Tools* (arXiv:2602.14690v4, Alware '26) | 2026-05-08 | [[context-engineering]], [[agent-harness]], [[sub-agents]] |
| Ugare, S. & Chandra, S. — *Agentic Code Reasoning* (arXiv:2603.01896v2, Meta) | 2026-03-04 | [[semi-formal-reasoning]], [[react-pattern]], [[swe-agents]] |

## Practitioner Guides: Agent Architecture (2025–2026)

| Source | Date | Concepts |
|---|---|---|
| OpenAI — *A Practical Guide to Building Agents* | 2025 | [[guardrails]], [[sub-agents]], [[agent-harness]], [[alignment]] |
| Anthropic — *Building Effective AI Agents: Architecture Patterns* | 2026 | [[sub-agents]], [[agent-harness]], [[context-engineering]] |
| Anthropic — *2026 Agentic Coding Trends Report* | 2026 | [[ai-agentic-programming]], [[sub-agents]], [[loop-engineering]] |
| Gulli, A. — *Agentic Design Patterns* (Springer) | 2025 | [[agentic-design-patterns]], [[guardrails]], [[context-engineering]], [[semi-formal-reasoning]] |
| Lau, W.C. — *Agentic AI Applications* (CUHK IERG5050 lecture) | 2025 | [[agent-harness]], [[sub-agents]] |

## Entity Pages

### Foundational AI Concepts (Turing, 1948–1951)
- [[turing-test]] — The Imitation Game as a criterion for machine intelligence; the nine objections
- [[learning-machines]] — Child machine, education by rewards/punishments; precursor to RL and pre-training

### Model Architecture & Training
- [[transformer]] — Architecture based solely on attention mechanisms
- [[self-attention]] — Attending to all positions in a sequence
- [[multi-head-attention]] — Parallel attention layers over different subspaces
- [[positional-encoding]] — Encoding sequence position in transformers
- [[bert]] — Bidirectional Encoder Representations from Transformers
- [[masked-language-modeling]] — Predicting masked tokens from context
- [[next-sentence-prediction]] — Predicting sentence relationships
- [[gpt-3]] — 175B parameter autoregressive language model
- [[scaling-laws]] — Power-law relationship between compute, data, and performance

### Capabilities & Paradigms
- [[in-context-learning]] — Task adaptation through prompts, no gradient updates
- [[emergence]] — Abilities that appear at scale without explicit design
- [[foundation-models]] — Models trained on broad data, adapted to many tasks
- [[homogenization]] — Consolidation around a few models and architectures
- [[alignment]] — Making AI systems helpful, honest, and harmless
- [[rlhf]] — Reinforcement Learning from Human Feedback
- [[instructgpt]] — GPT-3 fine-tuned with human feedback (RLHF)

### AI Agent Workflows (2026)
- [[prompt-engineering]] — Optimising single model inputs; precursor paradigm
- [[context-engineering]] — Designing the complete per-call context: config files, runtime selection, memory curation
- [[agent-harness]] — The environment and scaffolding one agent runs inside
- [[react-pattern]] — Reason + Act micro-loop; foundational pattern for agentic AI
- [[sub-agents]] — Spawned specialist agents; the maker/checker split; orchestration architectures
- [[verifiable-goal]] — Termination condition checkable independently of the producing agent
- [[loop-engineering]] — Designing the system that discovers work and prompts agents automatically
- [[ai-agentic-programming]] — LLM-based agents autonomously planning, executing, and adapting in software development
- [[agentic-design-patterns]] — 21 named patterns (Gulli, 2025): Prompt Chaining, Routing, Parallelization, Reflection, Tool Use, Planning, Multi-Agent, Memory Management, A2A, Guardrails, and more
- [[guardrails]] — Runtime safety constraints bounding agent behavior; layered defense at inference time
- [[swe-agents]] — LLM agents resolving GitHub issues end-to-end; SWE-Bench Verified benchmark
- [[semi-formal-reasoning]] — Structured certificate templates for execution-free code verification

## Tensions in the 2026 Agentic Engineering Sources

### 1. Training-Time Alignment vs. Runtime Guardrails
- [[rlhf|RLHF]]-based [[alignment]] produces a model with good general values. [[Guardrails]] enforce deployment-specific constraints at runtime. Both sources (OpenAI, 2025; Gulli, 2025) treat these as complementary, but they can conflict: an agent trained to be helpful may be frustrated by guardrails that prevent it from completing tasks the user legitimately wants.
- **Tension:** Tighter guardrails improve safety but reduce autonomy. The optimal balance shifts with task risk and maturity of agent reliability — there is no universal setting.

### 2. Single Agent vs. Multi-Agent: Complexity vs. Capability
- Anthropic internal research finds multi-agent systems outperform single agents by 90.2% for complex tasks. Yet multi-agent systems consume significantly more tokens, introduce coordination overhead, and create emergent behaviors that are harder to debug.
- **Tension:** The capability case for multi-agent systems is strong; the economics and observability case for single agents is also strong. OpenAI (2025) recommends maximizing single-agent capability first, adding agents only when the single agent demonstrably fails.

### 3. Context Engineering vs. Model Capability
- [[context-engineering]] (Galster et al., 2026; Gulli, 2025) asserts that *what the model sees* matters as much as *what the model knows*. A smaller model with well-engineered context can outperform a larger model with a cluttered or irrelevant context window.
- **Tension:** This implies investment in context engineering infrastructure (AGENTS.md, Skills, Hooks, runtime curation) is at least as important as model upgrades. Empirically, the 1,841 vs. 40 median commit count between AGENTS.md repos and Claude-only repos suggests mature projects invest heavily in this — but the causal direction is unclear.

### 4. Benchmark Progress vs. Long-Horizon Capability
- SWE-Bench Verified scores have climbed rapidly (SWE-Master: 70.8% TTS@8, 76.2% Pass@8 in Feb 2026). But SWE-Bench tests isolated, bounded GitHub issues. Long-horizon benchmarks (Vending-Bench 2, Terminal-Bench 2.0) test sustained autonomous operation over hundreds of steps.
- **Unresolved:** High SWE-Bench performance does not predict long-horizon performance. The benchmarks measure different things: short-burst patch quality vs. sustained planning and resource management over time.

### 5. Vibe Coding Productivity vs. Agentic Engineering Rigor
- GLM-5 (Zhipu AI/Tsinghua, 2026) frames the paradigm shift as vibe coding → agentic engineering. Vibe coding is fast but produces unverified output; agentic engineering is systematic but requires more infrastructure.
- **Tension:** The Anthropic 2026 Trends Report notes developers use AI for ~60% of work but can "fully delegate" only 0–20%. This gap is partly a verification problem: without [[guardrails]], [[semi-formal-reasoning|formal verification]], or [[verifiable-goal|verifiable goals]], fully delegated work remains risky.

## Tensions Across the Turing Sources and Modern AI

### 1. Behaviourism vs. Understanding
- Turing's [[turing-test]] deliberately sidesteps the question of whether machines *understand* anything — it tests only external behaviour. This was a pragmatic move, not a philosophical claim.
- Modern [[alignment]] research has reinstated the question: a model that behaves correctly in distribution may behave badly out of distribution, precisely because it has learned the surface behaviour without the underlying intent.
- **Tension:** The Turing Test criterion is necessary but not sufficient for safety. Passing the test does not rule out deceptive alignment.

### 2. Child Machine vs. Pre-Training at Scale
- Turing's [[learning-machines]] proposal begins with a nearly blank machine and applies education — a bottom-up approach.
- Modern [[foundation-models]] invert this: start with massive pre-training on broad data (effectively pre-loading a very large "education"), then adapt.
- **Resolution:** Both approaches validate Turing's intuition that *learning* is the right path; they differ only in whether the initial structure is blank or pre-loaded. [[rlhf]] (rewards/punishments over LLM outputs) is structurally identical to Turing's child machine training mechanism.

### 3. Turing's Universality vs. Modern Specialisation
- Turing argued in 1950 that universality makes separate special-purpose machines unnecessary: one digital computer, suitably programmed, can do any job.
- Wang et al. (2025) find the opposite pressure in practice: domain-specific agents (embedded systems, formal verification, high-performance computing) require specialised training and toolchains because general-purpose models fail on narrow technical constraints.
- **Unresolved:** Universality is a theoretical property; practical performance in specialised domains still requires domain adaptation. [[scaling-laws]] may eventually close this gap, or domain specificity may remain irreducible.

### 4. Turing's Timeline vs. Actual Progress
- Turing predicted (1950) that by 2000, computers could fool 30% of interrogators after 5 minutes. This has been exceeded — modern chatbots routinely fool judges in short exchanges.
- Yet Turing's deeper vision (machines that learn from scratch and pass the *full* test across all domains) remains unachieved. Narrow benchmark performance vs. general intelligence is the same gap.
- **Tension:** [[emergence]] in large models suggests qualitative jumps in capability, but each jump still leaves some domains where machines fail in ways Turing's mathematical objection predicts.

## Tensions Within the Loop Engineering Sources

### 1. Automation vs. Comprehension
- All five sources agree that loop engineering increases shipping velocity.
- All five sources also warn that velocity accelerates *comprehension debt* — the gap between what the codebase contains and what the engineer actually understands.
- **Unresolved:** The same loop design can accelerate an engineer who stays engaged or enable one who disengages. The sources offer no structural solution, only exhortation ("stay the engineer").

### 2. Token Economics vs. Capability Claims
- The loudest advocates for loop engineering work at large labs (Anthropic, OpenAI) with effectively unlimited token budgets.
- For teams on limited plans, a loop that spawns implementer + verifier sub-agents on every CI failure can exhaust a monthly budget before lunch.
- **Tension:** Loop engineering is easiest to recommend from a position of token abundance; the economics are part of the architecture for everyone else.

### 3. Verifiable Goals vs. Exploratory Work
- A well-engineered loop requires a verifiable stopping condition.
- Software development is often exploratory — the ideal end state is not known at the start of the task.
- **Unresolved:** Loop engineering as described works best for repeatable, well-scoped tasks. The sources acknowledge the mismatch with exploratory or creative work but offer no alternative framework.

### 4. Autonomy vs. Safety
- The productivity case for loops depends on running them unattended.
- Running agents unattended means making mistakes unattended — with no human in the loop until the damage surfaces.
- **Tension:** More autonomy requires stronger [[verifiable-goal]] design and [[sub-agents|sub-agent]] verification, which in turn costs more tokens and latency. The sources treat this as a design challenge rather than a fundamental limit.

## Contradictions and Tensions Between Papers

### 1. Bidirectional vs. Unidirectional Pre-training
- [[BERT]] argues that bidirectional [[masked-language-modeling]] is strictly more powerful than left-to-right LMs, showing large drops for unidirectional models on MRPC and SQuAD.
- [[GPT-3]] uses a unidirectional (left-to-right) autoregressive objective and achieves strong performance across many tasks, especially through [[in-context-learning]].
- **Resolution:** The choice depends on the task — bidirectional is better for understanding tasks (classification, QA); unidirectional is necessary for generation.

### 2. Fine-tuning vs. In-Context Learning
- [[BERT]] relies on fine-tuning — task-specific adaptation via gradient updates on thousands of labeled examples.
- [[GPT-3]] promotes [[in-context-learning]] — no gradient updates, just conditioning on a few examples in the prompt. The paper frames fine-tuning as brittle (spurious correlations, poor out-of-distribution generalization).
- [[InstructGPT]] combines both: fine-tuning with [[RLHF]] to align the model, then the aligned model can still be used with in-context prompts.
- **Tension:** Fine-tuning achieves better benchmark performance; in-context learning offers greater flexibility and less task-specific data.

### 3. Scaling Optimism vs. Caution
- [[Transformer]], [[BERT]], and [[GPT-3]] papers are largely optimistic — scaling improves performance, enables new capabilities, and follows predictable [[scaling-laws]].
- [[InstructGPT]] shows that a 1.3B **aligned** model outperforms a 175B **unaligned** one, suggesting that **alignment quality can matter more than raw scale**.
- The [[foundation-models]] report is deeply cautious — scaling drives [[homogenization]], creates single points of failure, centralizes power in industry, and risks amplifying biases.
- **Unresolved tension:** The field simultaneously pursues larger models and tries to manage their risks.

### 4. Benchmark Validity
- [[GPT-3]] evaluates extensively on standard NLP benchmarks and treats strong performance as evidence of capability.
- [[InstructGPT]] states explicitly: *"Public NLP datasets are not reflective of how our language models are used."* Only ~18% of real API usage involves classification/QA (well-covered by benchmarks); ~57% is open-ended generation and brainstorming (poorly covered).
- The [[foundation-models]] report adds that benchmarks cannot capture emergent failure modes.
- **Contradiction:** Standard benchmarks may give a misleading picture of real-world model quality and safety.

### 5. Value of Pre-training Objectives
- [[BERT]] uses [[masked-language-modeling]] + [[next-sentence-prediction]].
- [[GPT-3]] uses standard autoregressive LM (predicting the next token).
- [[InstructGPT]] uses all of the above as a starting point, then adds human preference data.
- **Tension:** What objective best captures "language understanding"? The papers disagree implicitly — [[BERT]] favors bidirectional context; [[GPT-3]] favors generative capability; [[InstructGPT]] favors human-judged quality.

### 6. Model Release Philosophy
- [[BERT]] was fully released (code + pretrained models), enabling widespread adoption and reproducibility.
- [[GPT-3]] was not released — only API access was provided. The paper acknowledges this limits external research.
- The [[foundation-models]] report explicitly critiques this loss of accessibility and its impact on academic research.
- [[InstructGPT]] similarly provides API access but not model weights.
- **Tension:** Open science vs. responsible deployment. The same scale that creates capability also creates risk, leading to reduced openness.
