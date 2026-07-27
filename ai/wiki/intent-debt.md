# Intent Debt

**Source:** Osmani, A. (2026-06-07). *Loop Engineering.* addyosmani.com. | Bouchard, L-F. (2026-06-11). *Loop Engineering Explained.* louisbouchard.ai.

Intent debt is the accumulated gap between what an autonomous agent loop needs to understand about a project and what it can access at the start of each run. Because agents start each session without memory of previous runs, they must re-derive project conventions, architecture decisions, recent context, and coding standards from scratch — unless that knowledge is written down and made accessible.

> "Skills are how the loop pays down intent debt — project knowledge written once and read every run instead of re-derived from scratch." — Loop Engineering, 2026

## The Mechanism

Every run of an [[agent-harness|agent loop]], the agent begins cold. It does not know:

- What conventions the project follows (naming, test structure, commit style)
- What has been tried and rejected in previous runs
- What is currently broken vs. intentionally incomplete
- What the human developer has decided but not yet committed

Without intervention, the agent will re-explore this territory every run — spending tokens, making redundant decisions, sometimes re-introducing patterns previously decided against. This is the debt: work the loop must pay repeatedly because the knowledge was never externalized.

## Paying Down Intent Debt

Intent debt is paid down by writing project knowledge into forms the loop can consume at the start of each run:

- **`CLAUDE.md` / `SKILL.md` files** — project conventions, architecture notes, what to avoid
- **`STATE.md` / `LOOP-STATE.json`** — what was tried last run, what the current goal is, what the loop is waiting for
- **Commit messages** — completed work that is now part of the observable repository state
- **Skills (slash commands)** — reusable procedures for recurring loop actions

The more intent is externalized, the less the loop re-derives from scratch each run, and the more effectively it can operate autonomously.

## Relationship

- [[loop-engineering]] — intent debt is a cost loop engineering is designed to manage; [[loop-engineering]] is the practice of building systems that pay it down systematically.
- [[agent-harness]] — the harness environment determines what context is available at loop start; a well-designed harness minimizes the cold-start problem.
- [[context-engineering]] — intent debt and context engineering address the same underlying problem: agents need the right information at the right time; intent debt frames it as accumulated cost, context engineering as infrastructure for solving it.
