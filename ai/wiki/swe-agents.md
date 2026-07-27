# SWE Agents

**Source:** Song, Z., et al. (2026). "SWE-Master: Training Software Engineering Agents with Reinforcement Learning from Environmental Feedback." arXiv:2602.03411v2 [cs.SE], 24 Feb 2026. Renmin University of China / BOSS Zhipin.

SWE agents are LLM-based autonomous agents designed to resolve real-world software engineering tasks end-to-end — locating faulty code, writing patches, and verifying fixes through automated test execution. Unlike code completion tools, SWE agents operate in full development environments, interacting with file systems, code navigation tools, and test runners across multi-step sessions.

## SWE-Bench Verified

The standard evaluation platform for SWE agents is **SWE-Bench Verified** (Chowdhury et al., 2024), a benchmark of real GitHub issues paired with test suites. A task is solved if and only if the agent's submitted patch causes all Fail-to-Pass (F2P) tests to pass while preserving all Pass-to-Pass (P2P) tests. This binary, execution-grounded criterion is more rigorous than code-quality metrics or LLM-judged correctness.

| Metric | Definition |
|---|---|
| **Fail-to-Pass (F2P)** | Tests that failed before the patch and must pass after |
| **Pass-to-Pass (P2P)** | Tests that passed before the patch and must still pass after |
| **Resolve rate** | Fraction of issues where the patch satisfies both F2P and P2P |

SWE-Master achieves **70.8% resolve rate** on SWE-Bench Verified with TTS@8, rising to **76.2%** with physical execution (Pass@8).

## Reasoning Models on SWE-Bench Verified

DeepSeek-R1 (DeepSeek-AI, 2025) achieves **49.2%** on SWE-Bench Verified using the agentless framework. This is below the top specialized SWE agents (SWE-Master: 76.2%) but above non-reasoning generalist models such as GPT-4o-0513 (38.8%) and Claude-3.5-Sonnet-1022 (50.8% is comparable). DeepSeek-R1 performs slightly better than its base model DeepSeek-V3 (42.0%), suggesting that general reasoning capability transfers to software engineering but does not yet match agents explicitly trained for the task.

The paper attributes the gap to limited RL training on software-engineering data: long evaluation times make it expensive to run SWE-Bench inside the RL loop. Future work proposed includes rejection sampling on software-engineering trajectories and asynchronous evaluation during RL.

| Model | SWE-Bench Verified (Resolved) |
|---|---|
| GPT-4o-0513 | 38.8% |
| Claude-3.5-Sonnet-1022 | 50.8% |
| DeepSeek-V3 | 42.0% |
| DeepSeek-R1 | 49.2% |
| OpenAI-o1-1217 | 48.9% |
| SWE-Master (Pass@8) | 76.2% |

## Post-Training Pipeline

SWE-Master's training follows a three-stage pipeline:

1. **Trajectory synthesis (SFT):** Teacher models (MiniMax-M2, GLM-4.6) generate agent interaction traces — full [[react-pattern|ReAct]]-loop trajectories of issue resolution. These are used to supervised-fine-tune a base model on high-quality agent behaviour.

2. **Reinforcement Learning from Environmental Feedback:** The SFT model is further trained with RL using real code execution as the reward signal. Pass/fail outcomes from test suite execution replace human preference judgments, making the reward objective and scalable. The R2E-Gym framework provides isolated Docker containers as the execution environment.

3. **Test-Time Scaling (TTS):** At inference time, an LLM-based evaluator scores multiple candidate patches without running them physically. This enables exploring and ranking solutions cheaply (TTS@8: 70.8%), with optional physical execution for the top candidate (Pass@8: 76.2%).

## Language Server Protocol (LSP) Navigation

SWE-Master replaces text-based search (grep) with **Language Server Protocol (LSP)** integration for code navigation. LSP provides IDE-grade structured queries: go-to-definition, find-all-references, type inference. LSP-based navigation outperforms grep-based navigation for agent code comprehension because:

- It resolves symbol names to definitions across file boundaries
- It returns structured, precise results rather than text matches
- It handles dynamic dispatch and type hierarchies that pattern-matching cannot

## Agent Interaction Loop

SWE agents operate in a ReAct loop inside a sandboxed environment:

```
Read issue → Locate faulty code (LSP) → Write patch → Run tests → Observe results → Revise
```

The [[agent-harness]] provides: file system access, LSP server, test runner, and an execution sandbox (Docker). The [[verifiable-goal]] is test suite pass/fail — externally verifiable without human judgment.

## Relationship

- SWE agents are the benchmark domain for [[ai-agentic-programming]] research; SWE-Bench Verified is the primary evaluation suite as of 2026.
- The [[react-pattern]] is the foundational micro-loop — locating → patching → testing → revising.
- [[sub-agents]] patterns (architect → coder → reviewer) appear in systems like SWE-Agent, AutoCodeRover, and ChatDev.
- The post-training pipeline (SFT → RL with execution feedback) is a domain-specific application of [[rlhf]] principles, replacing human preference signals with objective test execution results.
- [[semi-formal-reasoning]] extends SWE agent capabilities to patch equivalence verification without requiring a live execution environment.
- [[test-time-scaling|Test-time scaling]] is a form of inference-time search: multiple candidate solutions are generated and ranked before committing, analogous to beam search at the solution level rather than the token level.
- [[reasoning-model|Reasoning models]] such as DeepSeek-R1 show that general reasoning capability partially transfers to SWE tasks, but specialized SWE agents still outperform them, indicating that domain-specific RL training remains valuable.
