# Agent Harness

**Source:** Osmani, A. (2026-06-07). *Loop Engineering*. addyosmani.com; Greyling, C. (2026-06-09). *The Core of Loop Engineering*. cobusgreyling.medium.com; Bouchard, L-F. (2026-06-11). *Loop Engineering Explained*. louisbouchard.ai

An agent harness is the environment and scaffolding in which a single AI coding agent operates: the tools it can call, the files it can read, the context it receives, and the constraints on its behavior. Harness engineering is the practice of designing and tuning that environment.

## Distinction from Loop Engineering

The harness equips one agent for one run. [[loop-engineering]] sits one level above: it adds the heartbeat (schedule or trigger), the ability to spawn helpers, and the persistence mechanism that feeds state back into the next run.

| | Harness | Loop |
|---|---|---|
| **Scope** | One agent, one session | Many agents, many sessions |
| **Trigger** | Human initiates | Automated (schedule, event, goal) |
| **Memory** | Context window only | External state file survives session end |
| **Parallelism** | Single thread | Multiple worktrees, multiple agents |

## What a Harness Provides

- **Tool access** — code execution, file system, shell, search, test runners, MCP connectors
- **Context injection** — relevant code, documentation, conventions, prior errors
- **Behavioral constraints** — what the agent is and is not allowed to do (permissioning, stop conditions)
- **Output routing** — where results, diffs, and errors go after each agent turn

## Context Engineering

[[context-engineering|Context engineering]] is the discipline of designing what the harness assembles for each model call. Galster et al. (2026) identify eight configuration mechanism categories used by practitioners to engineer harness context across agentic coding tools:

| Mechanism | Examples |
|---|---|
| **Context Files** | `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` — persistent instructions loaded every session |
| **Settings** | `.claude/settings.json` — tool behavior, permissions, model parameters |
| **Skills** | `.claude/skills/` — reusable capability packages encoding domain knowledge |
| **Subagents** | `.claude/agents/` — definitions of specialized [[sub-agents]] for delegation |
| **Commands** | `.claude/commands/` — custom slash commands for reusable workflows |
| **Hooks** | `settings.json` hooks — shell commands that fire on tool events |
| **Rules** | `.cursor/rules/`, `.codex/rules/` — behavioral constraints |
| **MCP** | `.mcp.json` — Model Context Protocol server configuration |

**`AGENTS.md`** is the cross-tool agnostic standard adopted by Claude Code, Codex, Cursor, and GitHub Copilot Coding Agent. Repos using `AGENTS.md` show a median of 1,841 commits vs. 40 for Claude-only repos, indicating adoption by larger, more mature projects.

Context Files dominate adoption (61.5–100% across tools studied). Settings + Hooks co-occur most strongly (Cramér's V = 0.36), reflecting that practitioners who configure tool behavior also invest in event-driven automation.

## Relationship to Other Concepts

Harness engineering emerged from the same period as [[prompt-engineering]] matured: once prompts were well-understood, the next bottleneck was what the agent could *do* with a good prompt — which is determined by the harness.

Skills (`SKILL.md` files) are the mechanism that makes harness knowledge reusable: they encode conventions and build commands inside the harness so the agent does not re-derive them from scratch each session.

In [[loop-engineering]], the harness is the unit that the loop keeps re-invoking on a schedule, passing it updated state from the previous run.

[[guardrails]] are part of the harness's "behavioral constraints" layer: they run at inference time alongside the agent, enforcing deployment-specific policies regardless of what the agent's instructions say.
