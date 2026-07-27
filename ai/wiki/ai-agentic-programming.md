# AI Agentic Programming

**Source:** Wang, H., Gong, J., Zhang, H., Xu, J., & Wang, Z. (2025). "AI Agentic Programming: A Survey of Techniques, Challenges, and Opportunities." arXiv:2508.11126v2 [cs.SE], 15 Sep 2025. University of Leeds.

AI agentic programming is a paradigm in which LLM-based coding agents autonomously plan, execute, and interact with software development tools — compilers, debuggers, version control systems — to perform multi-step programming tasks. Unlike conventional code generation, these agents decompose goals, coordinate multi-step processes, and adapt based on feedback.

> "AI agentic programming represents a change toward intelligent systems that actively participate in the software development process." — Wang et al., 2025

## Defining Properties

Four properties distinguish agentic programming from earlier paradigms:

| Property | Meaning |
|---|---|
| **Autonomy** | Agents make decisions and take actions without continuous human supervision |
| **Interactivity** | Agents engage with external tools and environments during execution |
| **Iterative refinement** | Agents improve outputs based on intermediate feedback (test failures, compiler errors) |
| **Goal-orientation** | Agents pursue high-level objectives, decomposing them into sub-tasks |

## Historical Evolution

| Era | Paradigm | Mechanism |
|---|---|---|
| 1950s–1990s | Program synthesis | Formal specifications, deductive/inductive search |
| 2010s | Code completion | Next-token prediction, local context |
| 2021–2022 | Pretrained LLMs (zero/few-shot) | GPT, Codex, StarCoder — few-shot generation |
| 2023–2024 | **AI agentic programming** | Planning + tool use + multi-turn feedback + adaptation |
| 2025– | **Agentic engineering** | Systematic autonomous engineering across full SDLC; successor to "vibe coding" |

**Vibe coding** (GLM-5 report, Zhipu AI/Tsinghua, 2026) names the predecessor paradigm: rapid prompt-driven prototyping without rigor, where the developer accepts AI output without deeply verifying correctness. Agentic engineering is its systematic successor — agents that autonomously plan, verify, and iterate on engineering tasks end-to-end, not just generate plausible-looking code.

The transition was enabled by three trends: LLMs that can reason over multiple steps, rising availability of tool-calling APIs, and structured prompting techniques (CoT, [[react-pattern|ReAct]], scratchpad, modular prompting).

## Key Enablers

**Large language models:** Models like GPT-5, Claude Opus 4, Gemini, DeepSeek form the reasoning core — generating code, planning steps, calling tools, and synthesising results. Their [[in-context-learning]] capabilities allow adaptation to diverse codebases and task types without task-specific fine-tuning. Newer **[[reasoning-model|reasoning models]]** such as DeepSeek-R1 and OpenAI-o1 extend this core by generating long internal chain-of-thought traces before acting, improving performance on complex planning, math, and debugging tasks.

**Structured prompting:**
- *[[chain-of-thought|Chain-of-thought (CoT)]]:* explicit reasoning traces before acting
- *[[react-pattern|ReAct]]:* interleaved reasoning and tool-calling steps
- *Scratchpad:* working memory space for partial results and plans
- *Modular prompting:* separate planner, executor, and verifier roles

**Tool integration:** Agents call compilers, debuggers, test runners, linters, build systems, and version control. Tool interfaces range from natural language instructions to structured JSON schemas and Language Server Protocol calls. Without the ability to run code and observe results, an agent cannot close the feedback loop.

**State and context management:** Fixed context windows require strategies for long-running tasks: sliding windows, persistent external storage (vector DBs), summarization of prior actions, RAG retrieval of relevant history. Hierarchical memory — short-term interaction history, mid-term planning objectives, long-term domain knowledge — is an open research area. Reasoning models add a new memory consideration: the internal chain-of-thought can consume thousands of tokens, leaving less room for file context and conversation history.

## Reasoning Models in Agentic Programming

DeepSeek-R1 (DeepSeek-AI, 2025) demonstrates that reasoning models can be produced via reinforcement learning on verifiable tasks, without relying on massive human demonstration datasets. For agentic programming, this has two practical implications:

1. **Long-horizon planning improves:** on SWE-Bench Verified, DeepSeek-R1 resolves 49.2% of issues, approaching specialized SWE-agent systems and outperforming non-reasoning models like GPT-4o and Claude-3.5-Sonnet.
2. **Prompting conventions change:** DeepSeek-R1 performs worse with few-shot prompting. The recommended pattern is zero-shot problem description with explicit output format, not worked examples. This contradicts standard prompt-engineering practice for non-reasoning models.

## Behavioural Taxonomy

### Agentic Behaviour Dimensions

| Dimension | Poles |
|---|---|
| **Reactivity vs Proactivity** | Respond to user input ↔ initiate sub-tasks autonomously |
| **Single-turn vs Multi-turn** | One-shot response ↔ persistent context across interactions |
| **Tool-augmented vs Standalone** | External tool calls ↔ LLM reasoning only |
| **Static vs Adaptive** | Fixed workflow ↔ revises strategy based on feedback |

### System Categories

| Category | Description | Examples |
|---|---|---|
| **Interactive code assistants** | Reactive, single-turn, IDE-integrated | GitHub Copilot, Cursor, Amazon Q Developer |
| **Autonomous task-oriented** | Multi-step, persistent, minimal human intervention | Claude Opus 4, Google Jules, Devika |
| **Planning-centric** | Structured task decomposition first, then execution | CAMEL, Voyager, CodePlan |
| **Multi-agent collaborative** | Specialised role-based agents coordinating toward shared goals | SWE-Agent, ChatDev, AutoCodeRover |

## Relationship to Multi-Agent Systems

Multi-agent collaborative systems are an evolution of traditional multi-agent systems: fluid role assignment, context-adaptive behaviour, persistent memory, and direct tool integration distinguish them from earlier constrained simulation environments. Systems like SWE-Agent employ Architect, Coder, and Reviewer agents in structured dialogue; ChatDev simulates a full software company.

## Challenges

**Evaluation and benchmarking:** Early benchmarks (HumanEval, SWE-Bench) are heavily biased toward Python, small contained problems, and single-shot interaction. They do not capture multi-turn feedback, third-party library usage, or build pipeline management. [[swe-agents|SWE-Bench Verified]] has become the dominant 2026 benchmark for software engineering agents, using real GitHub issues with pass/fail test execution as the ground truth. Long-horizon benchmarks targeting sustained autonomous operation have emerged alongside it: **Vending-Bench 2** (run a simulated business over a full year of virtual time), **Terminal-Bench 2.0** (extended shell-based tasks), **MCP-Atlas** (multi-tool coordination across MCP servers), and **BrowseComp** (complex web research). These test capabilities that SWE-Bench cannot: sustained planning, resource management, and cross-domain tool orchestration over hundreds of steps.

**Context management:** Real-world tasks exceed typical context windows. Current agents cannot reliably reason over long dependency chains across files, or recall the full history of a multi-session debugging effort.

**Safety and alignment:** Agentic systems can invoke external tools, modify codebases, and commit changes without direct human oversight — introducing new dimensions of the [[alignment]] problem. Risks include propagating insecure patterns, leaking sensitive data, and susceptibility to prompt injection or poisoned APIs.

**Toolchain incompatibility:** Existing compilers, debuggers, and IDEs were designed for human developers. They abstract away internal state and provide coarse error messages unsuited to automated reasoning. Agents need structured feedback, transformation traces, and intermediate representations.

**Communication protocols for multi-agent systems:** No standard protocol exists for agent-to-agent communication. Current solutions rely on heterogeneous web services, introducing latency and limiting scalability.

## Comparison to Related Paradigms

| Paradigm | Scope | Feedback | Stops when |
|---|---|---|---|
| Program synthesis | Single function, formal spec | None | Proof found |
| Code completion | Single suggestion, local context | User acceptance | One response |
| [[prompt-engineering]] | One prompt-response exchange | Human re-prompt | Human satisfied |
| AI agentic programming | Full development workflow | Tool output, tests, human | Goal verified |
| [[loop-engineering]] | Recurring scheduled workflows | Tool output, verifier agent | [[verifiable-goal\|Verifiable goal]] met |

Loop engineering (practitioner concept) and AI agentic programming (academic concept) describe the same phenomenon from different angles: Wang et al.'s "feedback loops and self-improvement" (§2.4.5) and "autonomous task-oriented agents" categories correspond directly to what practitioners call loop engineering.

## Relationship to Other Concepts

- [[foundation-models]] provide the base capability that makes agentic programming possible — broad training enables instruction following, tool use, and code reasoning.
- [[in-context-learning]] is how agents adapt to unfamiliar codebases without fine-tuning.
- [[scaling-laws]] partially explain why agentic behaviour emerges: the planning and tool-use capabilities appear at sufficient model scale.
- [[emergence]] is the mechanism by which multi-step autonomous reasoning arose from pre-training objectives not designed to produce it.
- The [[turing-test]] is the 1950 criterion that agentic programming systems now routinely satisfy in narrow domains — they produce code that passes tests without explicit step-by-step instruction.
- [[learning-machines]] is Turing's 1948/1950 vision of the system; AI agentic programming is its 2023–2025 engineering realisation.
- [[reasoning-model|Reasoning models]] and [[test-time-scaling|test-time scaling]] are the newest capability layer: they allow agents to spend more inference-time computation on hard decisions before committing to code changes.
- [[chain-of-thought|Chain-of-thought reasoning]] is the internal representation that reasoning models use; agents can either consume the final summary or inspect the reasoning trace for debugging and verification.
