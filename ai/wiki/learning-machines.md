# Learning Machines

**Source:** Turing, A. M. (1948). "Intelligent Machinery." National Physical Laboratory Report; Turing, A. M. (1950). "Computing Machinery and Intelligence." *Mind* 49: 433–460, §7 "Learning Machines."

Rather than trying to programme an adult mind directly, Turing proposed beginning with a *child machine* — a system with minimal initial structure — and subjecting it to an education process. The result, he argued, would be an adult mind, and the path would be more tractable than specifying intelligent behaviour from first principles.

> "Instead of trying to produce a programme to simulate the adult mind, why not rather try to produce one which simulates the child's? If this were then subjected to an appropriate course of education one would obtain the adult brain." — Turing, 1950

## Three Components of an Adult Mind

Turing identifies three factors that shape an adult intelligence:
1. **Initial state at birth** — the fixed structure the mind begins with
2. **Education** — the systematic shaping process applied over time
3. **Other experience** — incidental learning outside formal education

The child machine corresponds to (1). Changes applied during training correspond to (2) and (3). The goal is to make (1) simple enough to be programmable, while allowing (2) to do the heavy lifting.

## Unorganized Machines (1948)

In the 1948 report, Turing introduced **unorganized machines** as a formal model for learnable systems:

- **Type A:** A network of randomly connected two-input NAND-equivalent units. The connections are arbitrary; no special organization is built in.
- **Type B:** Slightly more constrained — each unit also has two inputs, but with an interrupt mechanism (allowing the network to be modified). These can be educated without rebuilding.

The key idea: starting from an unorganized state and applying a training process (punishment/reward signals) organizes the machine toward useful behaviour. Turing noted that the infant human cortex resembles an unorganized machine of this kind.

## Learning by Rewards and Punishments

The training mechanism Turing describes is strikingly modern:

- Events preceding a **punishment signal** are made less likely to be repeated.
- Events preceding a **reward signal** are made more likely to be repeated.

This is the core mechanism of **reinforcement learning**, predating the formal RL literature by decades. Turing acknowledged that rewards and punishments alone are insufficient — symbolic communication (a "language") is also needed to transmit complex intent efficiently.

## The Learning Paradox

Turing addresses an apparent paradox: if the rules of operation of a machine are time-invariant, how can it learn (i.e., change its rules)?

His resolution: the top-level rules *are* fixed and describe how the machine processes all possible inputs across all time. What changes during learning are lower-level **sub-rules** — internal configurations that claim only ephemeral validity. "The rules which get changed in the learning process are of a rather less pretentious kind, claiming only ephemeral validity."

## Random Elements in Learning

A random component is useful in a learning machine when searching for solutions, because:
- The search space may be too large for systematic enumeration
- A good solution may be found faster by random sampling than by exhaustive search
- Randomness prevents getting stuck in local patterns

This foreshadows stochastic methods in machine learning (stochastic gradient descent, random initialization, dropout).

## Analogy to Evolution

Turing explicitly maps the child machine framework onto biological evolution:

| Learning | Evolution |
|---|---|
| Structure of the child machine | Hereditary material |
| Changes to the child machine | Mutations |
| Judgment of the experimenter | Natural selection |

The experimenter has an advantage over natural selection: directed mutations (targeted changes based on observed weaknesses) are faster than random mutations filtered by survival.

## Teacher Ignorance

An important feature of a learning machine: its teacher is "largely ignorant of quite what is going on inside." A well-trained child machine, like a well-educated human, reaches outcomes the teacher did not explicitly programme. This is Turing's direct counter to Lady Lovelace's objection (see [[turing-test]]) — that machines can only do what they are ordered to do.

## Relationship to Other Concepts

- Learning machines are Turing's constructive path to passing the [[turing-test]] — rather than hand-coding adult intelligence, build a system that can acquire it.
- The reward/punishment mechanism is a direct precursor to [[rlhf]] (Reinforcement Learning from Human Feedback), the technique used in [[instructgpt]] to align language models with human preferences.
- Unorganized machines anticipate the pre-training paradigm: a [[foundation-models|foundation model]] is trained on broad data from an initially random state, analogous to a Type B unorganized machine being educated.
- The learning paradox — fixed rules, changing sub-rules — maps onto modern ML: model weights are updated by gradient descent (a fixed rule), producing a system with different behaviour (changed sub-rules).
- [[emergence]] in large language models — capabilities appearing at scale without being explicitly programmed — is a large-scale realisation of Turing's prediction that educated child machines would do things their teachers had not anticipated.
