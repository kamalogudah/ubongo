# Agentic Design Patterns

**Source:** Gulli, A. (2025). *Agentic Design Patterns: A Hands-On Guide to Building Intelligent Systems.* Springer. Foreword by Saurabh Tiwary, VP & GM, CloudAI @ Google; thought leader perspective by Marco Argenti, CIO, Goldman Sachs; Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub.

Agentic design patterns are reusable solutions to recurring design and implementation challenges in building AI agent systems. Analogous to software design patterns (GoF), they provide a shared vocabulary and proven templates that developers can apply across frameworks. Gulli's taxonomy covers 21 patterns across four categories, with implementations in LangChain/LangGraph, Crew AI, and Google Agent Developer Kit (ADK).

> "Just as architectural patterns guide the construction of a building, or design patterns structure software, agentic design patterns provide reusable solutions for the recurring problems you'll face when bringing intelligent agents to life." — Gulli, 2025

## Pattern Taxonomy

### Part 1 — Workflow Patterns

| Pattern | Core mechanism |
|---|---|
| **Prompt Chaining** | Sequential pipeline where each LLM call's output feeds the next; decomposes complex tasks into focused steps |
| **Routing** | Classifies inputs and directs them to the appropriate specialized agent or sub-pipeline |
| **Parallelization** | Distributes independent subtasks across concurrent agents; aggregates results (fan-out/fan-in) |
| **Reflection** | Agent critiques and revises its own output in a self-correction loop, without external feedback |
| **Tool Use** | Agent selects and calls external tools (APIs, databases, code runners) to extend capabilities beyond trained knowledge |
| **Planning** | Agent decomposes a goal into a sequence of steps before executing; separates planning from execution |
| **Multi-Agent** | Multiple specialized agents coordinate toward a shared goal via division of labour |

### Part 2 — Agent Internal Patterns

| Pattern | Core mechanism |
|---|---|
| **Memory Management** | Strategies for storing and retrieving state: in-context (short-term), external storage (long-term), summarization |
| **Learning and Adaptation** | Agent refines its behaviour from feedback during or across sessions without full retraining |
| **MCP** | Model Context Protocol: standardized interface for agents to connect to external tools and data sources |
| **Goal Setting and Monitoring** | Mechanisms for defining, tracking, and evaluating progress toward goals |

### Part 3 — Robustness Patterns

| Pattern | Core mechanism |
|---|---|
| **Exception Handling and Recovery** | Agent detects failures (tool errors, unexpected outputs) and recovers via retry, fallback, or escalation |
| **Human-in-the-Loop** | Mechanism for routing decisions to human reviewers at defined checkpoints |
| **Knowledge Retrieval (RAG)** | Retrieval-Augmented Generation: agent retrieves relevant documents to ground responses in factual context |

### Part 4 — Advanced Patterns

| Pattern | Core mechanism |
|---|---|
| **Inter-Agent Communication (A2A)** | Structured direct messaging between agents; enables decentralized multi-agent collaboration without a central orchestrator |
| **Resource-Aware Optimization** | Manages compute, token, and latency budgets; matches model tier to task complexity |
| **Reasoning Techniques** | Structured reasoning methods (CoT, [[react-pattern\|ReAct]], [[semi-formal-reasoning|certificates]]) for multi-step inference |
| **Guardrails and Safety Patterns** | Runtime constraints bounding agent behavior; see [[guardrails]] |
| **Evaluation and Monitoring** | Continuous assessment of agent outputs against quality, safety, and performance criteria |
| **Prioritization** | Selects which tasks or subtasks to address first under competing demands and resource constraints |
| **Exploration and Discovery** | Agent proactively searches for new information or approaches beyond the immediate task |

## Agent Complexity Levels

Gulli defines four levels of agent sophistication:

| Level | Name | Capabilities |
|---|---|---|
| **0** | Core Reasoning Engine | LLM only; no tools, no memory; static knowledge base |
| **1** | Connected Problem-Solver | Tool use (search, APIs, databases); multi-step action sequences |
| **2** | Strategic Problem-Solver | Planning, [[context-engineering\|context engineering]], self-improvement feedback loops |
| **3** | Collaborative Multi-Agent Systems | Coordinated specialist agents; division of labour; emergent collective intelligence |

The field's trajectory is from Level 1 toward Level 3: single tool-using agents are already routine; collaborative multi-agent systems that reliably coordinate at Level 3 remain an active research frontier.

## Framework Implementations

- **LangChain / LangGraph** — flexible chaining and stateful graph-based orchestration
- **Crew AI** — role-based multi-agent coordination with structured task handoffs
- **Google ADK (Agent Developer Kit)** — Google AI infrastructure integration

## Fernandez's Pattern Vocabulary (2024)

Fernandez's *Patterns of Application Development Using AI* provides a complementary and partially overlapping pattern set grounded in Ruby-based production application development rather than agent orchestration frameworks. Key Fernandez patterns and their Gulli equivalents:

| Fernandez Pattern | Description | Gulli Equivalent |
|---|---|---|
| **[[narrow-the-path\|Narrow The Path]]** | Overarching philosophy: focus the model on the specific task via prompting, RAG, or fine-tuning | (motivating principle, not a named pattern) |
| **[[multitude-of-workers\|Multitude of Workers]]** | Decompose complex tasks into specialized AI worker components | Multi-Agent (Ch. 7) + Routing (Ch. 3) |
| **[[rag\|RAG]]** | Retrieve and inject external knowledge at inference time | Knowledge Retrieval (Ch. 14) |
| **[[tool-use\|Tool Use]]** | LLM invokes external functions/APIs | Tool Use (Ch. 5) |
| **Process Manager** | AI worker orchestrates multi-step business process with state persistence | Planning (Ch. 6) |
| **Ensemble** | Multiple workers vote on the same input | Parallelization (Ch. 4) |
| **Dynamic Selection** | Classifier worker routes to specialist workers | Routing (Ch. 3) |
| **Prompt Distillation** | LLM assists in creating and compressing prompts | (not named in Gulli) |
| **IQO (Intelligent Query Optimization)** | Query Analyzer + Query Rewriter to improve RAG retrieval | (RAG sub-pattern, not named separately) |

The Fernandez vocabulary foregrounds the *application developer's* perspective — Ruby classes, database-backed trigger messages, Railway Oriented Programming for error handling — rather than framework-level abstractions. This makes it complementary to Gulli's more framework-neutral taxonomy.

## Relationship

- Agentic design patterns formalize practitioner heuristics described in [[loop-engineering]]: the Reflection pattern corresponds to the maker/checker split; Parallelization maps to [[sub-agents|sub-agent]] parallelism in isolated worktrees.
- The [[react-pattern|ReAct]] pattern is subsumed under Reasoning Techniques (Part 4) as a core enabling mechanism for Tool Use and Planning patterns.
- [[context-engineering]] is the enabling skill for Level 2 agents: without disciplined context management, planning and self-improvement become noise.
- A2A (Inter-Agent Communication) directly addresses the missing standard protocol problem identified in [[ai-agentic-programming]] research (Wang et al., 2025).
- [[guardrails]] and [[semi-formal-reasoning]] are addressed as dedicated patterns (Ch. 18 and Ch. 17 respectively).
- [[swe-agents|SWE agent]] systems instantiate patterns from all four parts: Tool Use (LSP, test runner), Planning (issue decomposition), Reflection (patch revision), Multi-Agent (Architect/Coder/Reviewer), Exception Handling (test failure recovery).
