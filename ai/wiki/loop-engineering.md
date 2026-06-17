# Loop Engineering

**Source:** Osmani, A. (2026-06-07). *Loop Engineering*. addyosmani.com; Bouchard, L-F. (2026-06-11). *Loop Engineering Explained*. louisbouchard.ai; Greyling, C. (2026-06-09). *The Core of Loop Engineering*. cobusgreyling.medium.com; MindStudio Team (2026-06-09). *What Is Loop Engineering?*. mindstudio.ai; Kondrashov, A. (2026-06-10). *What Is Loop Engineering? AI Feedback Loops*. kilo.ai

Loop engineering is the practice of designing autonomous systems that discover work, prompt agents, verify results, persist state, and decide next actions — replacing the human as the turn-by-turn prompter of an AI coding agent.

> "Loop engineering is replacing yourself as the person who prompts the agent. You design the system that does it instead." — Addy Osmani

The term emerged in June 2026 after Peter Steinberger (creator of OpenClaw) and Boris Cherny (head of Claude Code at Anthropic) independently stated they had stopped prompting agents manually, instead writing loops that do the prompting.

## Position in the Paradigm Stack

The field has moved through successive layers:

| Layer | Focus |
|---|---|
| [[prompt-engineering]] | Shape a single model input for the best first response |
| Context engineering | Manage what information the model can see |
| [[agent-harness]] engineering | Build the environment one agent runs inside |
| **Loop engineering** | Design the recurring system that pokes agents, checks results, and feeds itself |

Each layer sits above the previous one. Loop engineering presupposes a working harness and adds scheduling, spawning, and persistence.

## What Makes a Loop Different from a Cron Job

A cron job runs a fixed script on a schedule. A loop runs an agent that observes the current state, chooses the next action, performs it, checks the result, and then decides whether to continue, retry, roll back, or stop. The decision-maker inside the loop is an LLM, not a deterministic script.

## Two Prerequisites

Before any other design, a loop requires:

1. **A trigger** — what starts the loop: a schedule, a CI failure, a pull request event, a Slack message, or a manual command.
2. **A [[verifiable-goal]]** — what tells the loop it can stop. Must be checkable by something other than the agent that did the work: tests passing, a type check clean, a reviewer model's verdict.

Without a verifiable goal, the loop is "a very confident token furnace" (Bouchard).

## The Five Building Blocks + Memory

A loop that runs unattended is a small system with six parts:

| Building Block | Role | Examples |
|---|---|---|
| **Automations** | Heartbeat — runs discovery and triage on a schedule | `/loop`, `/schedule`, cron, GitHub Actions |
| **Worktrees** | Prevent parallel agents from overwriting each other | `git worktree`, `isolation: worktree` on subagents |
| **Skills** | Externalise project knowledge so the agent doesn't start cold | `SKILL.md` files, `CLAUDE.md` |
| **Plugins / connectors** | Let the loop act in real tools, not just the filesystem | MCP servers for GitHub, Linear, Slack, databases |
| **[[Sub-agents]]** | Separate the maker from the checker | One agent implements; a different one verifies |
| **Memory / state** | Hold what was tried, what passed, what awaits a human across sessions | `STATE.md`, `LOOP-STATE.json`, Linear board |

Memory is "the spine of the whole thing" — the agent forgets between runs, but the repo does not.

## Loop Patterns

| Pattern | Description | Best for |
|---|---|---|
| **Retry loop** | Try → check → retry if failed | Short atomic tasks with clear pass/fail |
| **Plan-Execute-Verify** | Generate plan → execute step by step → verify each step | Multi-step tasks where order matters |
| **Explore-Narrow** | Explore multiple paths, then converge on the best | Debugging unknown errors, unfamiliar APIs |
| **Human-in-the-loop** | Agent runs until it needs clarification, then pauses | Tasks where the cost of a wrong assumption is high |

The [[react-pattern]] (Reason + Act) is the foundational micro-loop underlying most of these.

## The Core AI Coding Loop

Most agentic coding workflows reduce to:

1. **Plan** — break the request into concrete steps
2. **Search** — find relevant files, symbols, tests, conventions
3. **Modify** — make the smallest coherent code change
4. **Verify** — run type checks, tests, builds, linters
5. **Repair** — use verification output to fix mistakes
6. **Summarize** — record what changed, what passed, what remains

The power is in closing the loop: a test failure is new context, not just an error message.

## What a Loop Still Does Not Do

- **Verification remains human** — "done" is a claim by the loop, not a proof. The [[verifiable-goal]] helps but does not replace reading the diff.
- **Comprehension debt grows faster** — the faster the loop ships code you did not write, the larger the gap between what exists and what you understand.
- **Cognitive surrender is the trap** — two engineers can build the identical loop and get opposite outcomes. One uses it to move faster on work they understand deeply; the other uses it to avoid understanding the work. The loop does not know the difference.

## Risks and Failure Modes

| Failure Mode | Cause | Fix |
|---|---|---|
| Infinite loop | No exit condition | Define termination before writing loop logic |
| Thrashing | Unclear goal or noisy validation | Narrow the objective; use reliable observation source |
| Context drift | Agent ignores new failures or user edits | Refresh context after meaningful observations |
| Overfitting to tests | Tests pass but product requirement missed | Combine automated tests with requirement review |
| Token explosion | Sub-agents and frequent cadences multiply fast | Hard caps on iterations, dollar budget, no-progress detection |
| Unsafe autonomy | Agent runs destructive commands unattended | Permissioning, scoped tools, human approval for risky actions |

## Relationship to Other Concepts

- Loop engineering sits one level above [[agent-harness]] engineering — the harness runs on a timer, spawns helpers, and feeds itself.
- [[Sub-agents]] are the structural mechanism that lets the loop separate making from checking.
- Skills are how the loop pays down [[intent-debt]] — project knowledge written once and read every run instead of re-derived from scratch.
- The [[react-pattern]] is the foundational reasoning micro-loop inside each agent turn.
- Boris Cherny's claim that loops would be "the feature they'd be proudest of in 10 years" reflects the same trajectory of [[scaling-laws]] — leverage moves from raw compute to system design.
