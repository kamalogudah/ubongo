# Verifiable Goal

**Source:** Osmani, A. (2026-06-07). *Loop Engineering*. addyosmani.com; Bouchard, L-F. (2026-06-11). *Loop Engineering Explained*. louisbouchard.ai; MindStudio Team (2026-06-09). *What Is Loop Engineering?*. mindstudio.ai; Kondrashov, A. (2026-06-10). *What Is Loop Engineering? AI Feedback Loops*. kilo.ai

A verifiable goal is a termination condition for an AI agent loop that can be checked by something other than the agent that produced the work. It is the mechanism that allows a loop to stop on its own and that gives the word "done" any meaning.

## Why It Matters

Without a verifiable goal, a [[loop-engineering]] system either runs forever or stops arbitrarily. Crucially, the agent doing the work is structurally unsuited to judge its own completion — it is biased toward claiming success. A verifiable goal externalises the stopping condition to an independent checker.

> "A verifiable goal is what tells the loop it can stop. Otherwise you did not build a loop. You built a very confident token furnace." — Louis-François Bouchard

## Types of Verifiable Goal

| Type | Example | Checker |
|---|---|---|
| Deterministic | All tests pass and lint is clean | Test runner + linter |
| Structural | Type checks pass with zero errors | Compiler / type checker |
| Behavioral | No regression in the specified browser scenario | Automated browser test |
| Model-judged | UI matches the provided design spec | Reviewer [[sub-agents\|sub-agent]] |
| Human-in-the-loop | Reviewer approves the diff before merge | Human engineer |

Deterministic goals (tests, type checks) are preferred because they are cheap, fast, and unambiguous. Model-judged goals are used when the acceptance criterion is subjective or visual.

## The `/goal` Primitive

Both Claude Code and Codex implement a `/goal` command that keeps an agent working across turns until a stated verifiable condition holds. After every turn, a *separate* small model checks whether the condition is met — this is the [[sub-agents|maker/checker split]] applied to the stopping condition itself. The working agent cannot declare itself done.

## What Makes a Goal Verifiable

A goal is verifiable if it can be evaluated without the creator's judgement. Indicators:

- **Specific:** "All unit tests in `test/auth` pass" rather than "auth works"
- **Testable:** The evaluation can be automated (run a command, check exit code)
- **Scoped:** Does not cover more than the current task
- **Independent:** Evaluated by something other than the agent that did the work

## Goal Design Pitfalls

- **Vague stopping condition** — "make the app better" has no exit criterion; the agent will either loop indefinitely or stop at an arbitrary point
- **Overfitting to tests** — a goal defined only as "tests pass" can be satisfied by deleting the failing tests or hard-coding expected values; product-visible behaviour should also be checked
- **Moving target** — in exploratory software work the ideal end state is not known upfront; a loop with a vague goal will optimise toward whatever fuzzy sentence it received

## Relationship to Other Concepts

- Verifiable goals are the second prerequisite for a functioning [[loop-engineering]] system (the first being a trigger).
- The [[react-pattern]] uses an intra-turn stopping condition analogous to a verifiable goal: the micro-loop terminates when the model judges the immediate action complete, but only the loop-level goal provides the outer termination boundary.
- [[Alignment]] research faces the same design problem at the model level: specifying what "good" looks like in a way that cannot be gamed by an optimising system (Goodhart's Law).
