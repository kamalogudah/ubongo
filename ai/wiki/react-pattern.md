# ReAct Pattern

**Source:** MindStudio Team (2026-06-09). *What Is Loop Engineering?*. mindstudio.ai; Kondrashov, A. (2026-06-10). *What Is Loop Engineering? AI Feedback Loops*. kilo.ai — citing Yao et al., Princeton & Google, 2022

The ReAct pattern (Reason + Act) is the foundational micro-loop of agentic AI systems. It interleaves explicit reasoning steps with action steps: the model thinks out loud, takes an action, observes the result, reasons again, and acts again. This cycle repeats until the task is complete or blocked.

## The Cycle

```
Observe current state
  → Reason about what to do next  (Reason)
  → Take an action via a tool     (Act)
  → Observe the result
  → Reason about the outcome
  → Act again, or stop
```

## Origin

The ReAct pattern was introduced in research from Princeton University and Google (Yao et al., 2022) as a method for combining chain-of-thought reasoning with tool use. It contrasted with pure reasoning chains (which could not interact with an environment) and pure action sequences (which lacked explicit reasoning).

## In Coding Agents

In code-generation contexts, the ReAct cycle maps onto:

1. Understand the goal
2. Write or modify code
3. Run the code and observe output or error
4. Reason about what went wrong
5. Revise and re-run
6. Repeat until tests pass or the task is complete

The key property is that *the model uses evidence from each action to inform the next one*. An agent without this cycle generates code once and cannot adapt to runtime failures, environment-specific issues, or test results.

## ReAct in the Structured Prompting Family

Wang et al. (2025) position ReAct within a broader family of structured prompting techniques that enable agentic behaviour:

| Technique | Mechanism |
|---|---|
| **Chain-of-thought (CoT)** | Explicit reasoning traces before acting; improves accuracy on multi-step problems |
| **ReAct** | Interleaved reasoning + tool calls; enables environment interaction |
| **Scratchpad** | Working memory space for partial results and hypotheses |
| **Modular prompting** | Separates planner, executor, verifier into distinct functional roles |

Together these techniques allow [[ai-agentic-programming|AI coding agents]] to "decompose complex problems, retain intermediate states, and revise their behaviour in light of new evidence."

## Semi-Formal Reasoning: A Structured Complement

[[semi-formal-reasoning|Semi-formal reasoning]] (Ugare & Chandra, Meta, 2026) is a structured prompting alternative optimized for *verification* tasks where ReAct's dynamic tool-use loop is unnecessary.

| | ReAct | Semi-formal reasoning |
|---|---|---|
| **Use case** | Implementation, exploration | Verification, patch review |
| **Mechanism** | Interleaved reasoning + tool calls | Template-constrained certificate |
| **Execution needed** | Yes — acts on environment | No — traces execution mentally |
| **Output** | Next action | Binary verdict with justification |
| **Auditability** | Reasoning may be implicit | Full explicit premises and trace |

The two patterns are complementary in a [[sub-agents|maker/checker]] workflow: a ReAct-loop implementer agent produces a patch; a semi-formal reasoning checker agent produces a certificate verifying it. The certificate explicitly lists the execution traces and counterexample attempt, making the checker's reasoning human-reviewable.

## Relationship to Loop Engineering

ReAct is the intra-turn reasoning loop; [[loop-engineering]] operates at a higher cadence — across sessions, with persistence, scheduling, and spawned helpers. A single iteration of a [[loop-engineering]] workflow may contain many ReAct micro-cycles.

The [[verifiable-goal]] that a loop uses to decide when to stop is the loop-level analogue of ReAct's termination condition at the turn level.

ReAct also underpins the [[sub-agents]] maker/checker split: the checker runs its own ReAct cycle with different observations (the diff, the spec, the tests) than the maker used.
