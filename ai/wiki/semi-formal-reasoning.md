# Semi-Formal Reasoning

**Source:** Ugare, S. & Chandra, S. (2026). "Agentic Code Reasoning." arXiv:2603.01896v2 [cs.SE], 4 Mar 2026. Meta.

Semi-formal reasoning is a structured prompting methodology for LLM-based code reasoning agents that requires the model to construct explicit premises, trace execution paths step by step, and derive formal conclusions before asserting a verdict. The approach acts as a *certificate* — a structured artifact that prevents unsupported claims and makes the reasoning chain auditable.

## The Certificate Template

```
DEFINITIONS
  [Formal definitions of relevant symbols, types, and invariants]

PREMISES
  [Statements the agent can assume as given, with sources]

ANALYSIS OF TEST BEHAVIOR
  For each relevant test:
    Claim: [What the test is checking]
    Execution trace: [Step-by-step execution of the patch against the test]

COUNTEREXAMPLE
  [Attempt to construct an input that falsifies the claim, or assert none exists]

FORMAL CONCLUSION
  [Binary verdict with justification]
```

The counterexample section is structurally important: it forces the model to actively try to disprove its own claim before asserting it, which reduces overconfident verdicts.

## Application: Patch Equivalence Verification

Ugare & Chandra apply semi-formal reasoning to **patch equivalence verification**: given two different patches that both address the same bug, do they produce identical test outcomes?

This is an agent task — the agent actively explores the repository, reads both patches, and traces their behaviour against the test suite — but requires no sandboxed execution. Ground truth is obtained from actual test execution, enabling evaluation at scale without human annotation.

## Empirical Results

| Task | Standard prompting | Semi-formal reasoning |
|---|---|---|
| Patch equivalence | 78% | **88%** (+10pp) |
| Code QA (RubberDuckBench) | 78% | **87%** (+9pp) |
| Fault localization Top-5 | baseline | **+5–12pp** |

## Contrast with ReAct

| | [[react-pattern\|ReAct]] | Semi-formal reasoning |
|---|---|---|
| **Mechanism** | Interleaved reasoning + tool calls | Template-constrained structured reasoning |
| **Execution** | Requires environment interaction | Execution-free (traces are mental simulations) |
| **Output** | Next action or observation | Certificate with binary verdict |
| **Strength** | Dynamic adaptation to runtime results | Verifiable, structured inference chain |
| **Weakness** | Reasoning may be implicit and hard to audit | Requires well-defined certificate schema |

Semi-formal reasoning is most useful for *verification* (checking a claim about existing code). For *implementation* (producing new code), ReAct's dynamic loop is more appropriate. The two are complementary: a [[sub-agents|checker sub-agent]] could apply semi-formal reasoning to verify the patch produced by a ReAct-loop implementer.

## Relationship

- Semi-formal reasoning is a structured prompting technique within the broader family that includes [[chain-of-thought|chain-of-thought]], [[react-pattern|ReAct]], and scratchpad reasoning — see [[ai-agentic-programming]].
- It operationalizes [[verifiable-goal]] thinking at the reasoning level: the certificate itself is the structured verifiable artifact.
- Applied to [[swe-agents|SWE agent]] verification, it improves patch quality assessment without requiring a live execution environment.
- The explicit audit trail (premises, execution traces, counterexample attempt) addresses [[alignment]] requirements for agentic explainability: a human can read the certificate to understand why a verdict was reached.
- [[reasoning-model|Reasoning models]] such as DeepSeek-R1 generate implicit chain-of-thought traces rather than explicit certificates. Semi-formal reasoning could be applied on top of these traces to make the reasoning auditable and verifiable, bridging emergent reasoning with structured verification.
