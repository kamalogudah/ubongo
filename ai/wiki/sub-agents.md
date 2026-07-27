# Sub-agents

**Source:** Osmani, A. (2026-06-07). *Loop Engineering*. addyosmani.com; Greyling, C. (2026-06-09). *The Core of Loop Engineering*. cobusgreyling.medium.com; MindStudio Team (2026-06-09). *What Is Loop Engineering?*. mindstudio.ai; Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub.

Sub-agents are specialised AI agent instances spawned by an orchestrating agent or loop to handle discrete subtasks, each with distinct instructions and optionally a different model. The central structural principle is the **maker/checker split**: the agent that produces work should not be the one that evaluates it.

## The Maker/Checker Principle

> "The model that wrote the code is way too nice grading its own homework." — Addy Osmani

A single agent is structurally biased toward approving its own output. A second agent with separate instructions, a clean context, and sometimes a stronger model catches the failures the first agent reasoned itself into. This is not a model limitation — it is a structural one.

The maker/checker split is why the `/goal` primitive in Claude Code uses a *fresh* model to decide whether the stopping condition has been met, rather than letting the working agent grade itself.

## Typical Division of Labour

| Role | Task | Model choice |
|---|---|---|
| Explorer | Triage, read codebase, identify scope | Fast, cheap |
| Implementer | Write code, make changes | Mid-tier |
| Verifier | Check diff against spec, run targeted tests, review | Strongest available |

## Configuration

Sub-agents are defined in tool-specific config files:

- **Codex app:** TOML files in `.codex/agents/` with fields for `name`, `description`, `instructions`, `model`, and `reasoning_effort`
- **Claude Code:** Markdown-based definitions in `.claude/agents/` with similar fields; also supports `agent teams` that pass work between each other

Each sub-agent gets its own context window — it does not inherit the orchestrator's conversation history. This is a strength (no contamination from the maker's reasoning) and a cost (each sub-agent pays its own token bill).

## Sub-agents in Loop Engineering

Inside a [[loop-engineering]] workflow, sub-agents are what let the loop act on many findings in parallel without file collisions. Each sub-agent typically runs in its own git worktree so their edits cannot overwrite each other.

The loop orchestrator:
1. Reads the state file to find actionable items
2. Spawns an implementer sub-agent in an isolated worktree for each item
3. Spawns a verifier sub-agent to review the implementer's diff
4. Routes pass/fail outcomes back to the state file

## Token Cost

Sub-agents burn more tokens than single-agent workflows because each one runs its own model and tool calls independently. The design guidance is to spend sub-agents where a second opinion is worth paying for — verification steps and high-risk decisions — and use cheaper, faster agents for triage and exploration.

## Orchestration Architectures

Multi-agent systems organize around two coordination philosophies (OpenAI, 2025; Anthropic, 2026):

**Manager pattern (centralized):** A central "manager" agent coordinates specialist agents by calling each as a tool. The manager retains full context and synthesizes all outputs. Agents are treated as tools — they receive a task and return a result. Best when one agent needs to control workflow execution and synthesize results for the user.

**Decentralized pattern (handoffs):** Agents operate as peers and hand off control to one another. A triage agent routes to a specialist, which then fully takes over — including user interaction. There is no persistent central synthesizer. Best when specialists should fully own their domain without reporting back.

Anthropic internal research finds that for complex tasks requiring multiple simultaneous directions, **multi-agent systems outperform single-agent systems by 90.2%**. The key insight: intelligence reaches a threshold where teams of specialists accomplish far more than individuals.

## Inter-Agent Communication (A2A)

The **Agent-to-Agent (A2A)** protocol (Gulli, 2025, Ch. 15) is an emerging standard for structured direct messaging between agents without a central orchestrator. A2A enables:
- Peer-to-peer capability discovery (agents advertise what they can do)
- Structured task handoffs with explicit context passing
- Decentralized multi-agent coordination that scales beyond hierarchical trees

A2A addresses the open protocol problem identified in [[ai-agentic-programming]] research: no standard agent communication protocol has existed, forcing current systems to rely on heterogeneous web services and custom interfaces.

## Fernandez's "Multitude of Workers" Framing (2024)

Fernandez's [[multitude-of-workers]] concept describes the same architecture from an application developer's perspective. Where Osmani focuses on orchestration and the maker/checker split, Fernandez emphasizes the *microservices analogy*: each AI worker is a loosely coupled, independently deployable component with a clear interface (system prompt + function signatures).

Key additions from the Multitude of Workers framing:

- **Process Manager pattern:** An AI worker can orchestrate an entire multi-step business process — receiving a trigger message, maintaining state via conversation transcript, calling subsidiary tools sequentially or in parallel, and signaling completion. Trigger messages should be persisted as database-backed objects for auditability and failure recovery.
- **Ensemble workers:** Multiple workers independently process the same input with different models or prompts; the final output is determined by majority vote. This extends the maker/checker split to N-way verification.
- **Dynamic selection:** A lightweight classifier worker (using a small, fast model) routes incoming queries to the appropriate specialist worker at runtime — the equivalent of Gulli's Routing pattern at the worker level.
- **Model tier matching:** Different workers can use different models — a fast, cheap model for classification; a capable mid-tier model for generation; the strongest available model for verification. This is the cost optimization layer.

## Relationship to Other Concepts

- Sub-agents are one of the five core building blocks of [[loop-engineering]], alongside automations, worktrees, skills, and plugins.
- The [[react-pattern]] operates inside each sub-agent's own reasoning loop.
- The maker/checker split is also how the [[verifiable-goal]] mechanism works: a checker agent decides when the loop's goal has been met.
- Multi-agent coordination is the loop-level analogue of the [[alignment]] problem at the model level — you want each agent to pursue the right sub-goal without undermining the whole system.
- [[agentic-design-patterns]] (Gulli, 2025) formalizes multi-agent coordination as the Multi-Agent workflow pattern (Ch. 7) and inter-agent communication as the A2A pattern (Ch. 15).
- [[guardrails]] become more critical in multi-agent systems: errors can propagate through agent pipelines before any human review point is reached.
