# Context Engineering

**Source:** Galster, M., Yilmaz, M., Farshidi, S., & Taibi, D. (2026). "Configuring Agentic AI Coding Tools: An Empirical Study." Alware '26, ACM, 8 May 2026. Universities of Bamberg, Heidelberg, and Singapore. arXiv:2602.14690v4; also Gulli, A. (2025). *Agentic Design Patterns*, Appendix A and §Level 2; Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub.

Context engineering is the practice of designing and managing the complete input — the *context* — that an agent harness assembles for each model call. Unlike [[prompt-engineering]], which optimizes a single prompt-response exchange, context engineering governs what information a model sees across an entire session: which files are loaded, which prior results are retained, which tools are described, and how much detail is included at each step.

> "Context engineering: the strategic process of selecting, packaging, and managing the most relevant information for each step. It effectively curates the model's limited attention to prevent overload and ensure high-quality, efficient performance." — Gulli, 2025

## Configuration Mechanisms

Galster et al. (2026) identify eight categories of configuration mechanisms practitioners use to engineer context across agentic coding tools (Claude Code, GitHub Copilot Coding Agent, Codex, Cursor):

| Mechanism | File examples | Purpose |
|---|---|---|
| **Context Files** | `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` | Persistent instructions loaded every session |
| **Settings** | `.claude/settings.json`, `.codex/config.toml` | Tool behavior, permissions, model parameters |
| **Skills** | `.claude/skills/`, `.github/skills/` | Reusable capability packages encoding domain knowledge |
| **Subagents** | `.claude/agents/`, `.cursor/agents/` | Definitions of specialized sub-agents for delegation |
| **Commands** | `.claude/commands/` | Custom slash commands encoding reusable workflows |
| **Hooks** | `settings.json` hooks section | Shell commands that fire on tool events (pre/post tool call) |
| **Rules** | `.cursor/rules/`, `.codex/rules/` | Constraints on agent behavior (style, safety, scope) |
| **MCP** | `.mcp.json`, `.codex/config.toml` | Model Context Protocol server configuration |

## The AGENTS.md Standard

`AGENTS.md` is a cross-tool agnostic context file adopted across Claude Code, Codex, Cursor, and GitHub Copilot Coding Agent. Unlike tool-specific files (`CLAUDE.md`, `GEMINI.md`), `AGENTS.md` defines project context and conventions in a format any conforming tool will respect.

Empirical finding from 2,853 repos: repositories using `AGENTS.md` have a **median of 1,841 commits** compared to **40 for Claude-only repos** — indicating that `AGENTS.md` adoption is associated with larger, more mature, or multi-tool projects.

## Empirical Adoption Patterns (2,853 repos)

| Finding | Data |
|---|---|
| Context Files dominate | 61.5–100% adoption across tools |
| Skills/Subagents grow more slowly | Comparatively low adoption relative to Context Files |
| Settings + Hooks co-occur most strongly | Cramér's V = 0.36 |
| Settings + Skills co-occur moderately | V = 0.15–0.24 |
| Context Files and Rules co-occur less than expected | Unexpected negative association |

The strong Settings + Hooks co-occurrence suggests that practitioners who configure tool behavior also invest in event-driven automation; the weak Context Files + Rules co-occurrence suggests these serve different use cases rather than stacking.

## Context Engineering vs. Prompt Engineering

| | [[prompt-engineering\|Prompt Engineering]] | Context Engineering |
|---|---|---|
| **Scope** | One prompt-response exchange | Full session — all inputs across all turns |
| **What is optimized** | Wording and structure of the prompt text | What information the model sees, and when |
| **Mechanism** | Prompt text | Config files, memory, tool descriptions, hooks |
| **Era** | 2021–2023 | 2024– |
| **Agent level (Gulli)** | Level 0–1 capability | Level 2 capability |

## Runtime Context Management

Beyond configuration artifacts, context engineering encompasses runtime decisions: which intermediate results to keep in the context window, which to summarize, and which to discard. A context-engineering agent resolving a bug:

1. Reads the issue → loads only the referenced files (not the full repo) via LSP
2. Runs tests → packages only the failing test output (not all logs) into context
3. Writes the patch → passes only the diff and failing tests to the verifier

Each step minimizes context noise while retaining sufficient evidence for the next action.

## Context Engineering for Reasoning Models

[[reasoning-model|Reasoning models]] such as DeepSeek-R1 add a new context-management constraint: the internal chain-of-thought can consume thousands of tokens, leaving less room for file context, conversation history, and tool outputs. DeepSeek-R1 caps benchmark outputs at 32,768 tokens, and the reasoning trace is not user-visible by default — only a final summary is shown. This means context engineering for reasoning agents must decide:

- How much of the reasoning trace to expose to downstream tools or verifiers
- Whether to strip the `<think>` block before feeding output into other agents or evaluation frameworks
- How to budget tokens between reasoning, file context, and conversation history

The separation of reasoning trace from final answer is itself a context-design decision: it keeps the user's channel clean while preserving an audit trail for verification.

## Fernandez's Latent Space Framing (2024)

Fernandez approaches the same problem from a model-internal perspective using the concept of [[latent-space|latent space]] navigation. Where Galster et al. focus on the *infrastructure* for managing context (config files, hooks, skills), Fernandez focuses on the *cognitive problem* context engineering solves: keeping the model's generative process in the right neighborhood of its latent space.

His [[narrow-the-path]] philosophy is the practitioner articulation of context engineering: developers must actively constrain the model's generative behavior through:

- **System prompts** — the first context injection; establishes persona, scope, and constraints before any user input
- **[[rag|RAG]]** — injects domain-specific, up-to-date knowledge at inference time; the most powerful form of context augmentation
- **Hyperparameter control** — temperature, top-p, top-k, frequency penalties; tune the model's traversal behavior within the injected context

Fernandez's addition to the context engineering concept: the **separation of instructions from data** as a structural context design principle. Mixing instructions (which the model should follow) with data (which the model should process) creates security vulnerabilities analogous to SQL injection. Using XML-style tagging (`<Instruction>`, `<Documents>`, `<UserQuery>`) to partition context is both a safety measure and a clarity improvement.

## Relationship

- Context engineering is the discipline that fills in "context injection" in the [[agent-harness]] definition: what information the harness selects and assembles is the subject of context engineering.
- Configuration mechanisms (AGENTS.md, Skills, Hooks) are the static side; runtime context selection is the dynamic side.
- [[agentic-design-patterns]] (Gulli, 2025) treats context engineering as the core enabling skill for Level 2 agents.
- [[swe-agents|SWE agent]] performance depends directly on context engineering choices: LSP-based file selection outperforms full-repo loading because the model's attention is better focused.
- [[loop-engineering]] automation depends on context engineering: the loop must assemble current state correctly before each agent invocation.
- [[sub-agents]] gain their independence partly from context engineering — each sub-agent receives a curated context for its specific role, not the full orchestrator history.
