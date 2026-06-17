# Turing Test

**Source:** Turing, A. M. (1950). "Computing Machinery and Intelligence." *Mind* 49: 433–460; Turing, A. M. (1951). "Can Digital Computers Think?" BBC Radio broadcast, 15 May 1951; Turing, A. M. (1948). "Intelligent Machinery." National Physical Laboratory Report.

The Turing Test is a criterion for machine intelligence proposed by Alan Turing to replace the unanswerable question "Can machines think?" with an operationalised, behavioural substitute: can a machine perform indistinguishably from a human in a text-based interrogation?

## The Imitation Game

The original setup involves three participants in separate rooms:
- **Interrogator (C)**: must determine which of the other two is the man and which is the woman
- **Man (A)**: tries to cause the wrong identification
- **Woman (B)**: tries to help the interrogator

Turing's proposal: replace A with a digital computer. If the interrogator fares no worse at identifying the human when the machine plays A than when a man plays A, the machine has passed.

The substitution reframes the question. Instead of "Can machines think?" — a question Turing considers "too meaningless to deserve discussion" — we ask: "Are there imaginable digital computers which would do well in the imitation game?"

## Digital Computers and Universality

Turing's case for digital computers rests on two properties:

**Discrete-state machines:** Digital computers move by discrete jumps between distinct states, making their future behaviour in principle predictable from their current state. This gives them mathematical tractability absent in continuous (analogue) machines.

**Universality:** Any discrete-state machine can be simulated by a suitably programmed digital computer. The implication: if there exists *any* imaginable machine that could pass the imitation game, there exists a digital computer that could be programmed to pass it. "Considerations of speed apart, it is unnecessary to design various new machines to do various computing processes. They can all be done with one digital computer, suitably programmed for each case."

Turing predicted that by the end of the twentieth century, computers with storage capacity ~10⁹ binary digits could be programmed to fool an average interrogator 30% of the time after five minutes of questioning.

## The Nine Objections

Turing systematically addressed objections to machine intelligence:

| Objection | Claim | Turing's Response |
|---|---|---|
| **Theological** | God gave souls only to humans; machines cannot think | Restricts God's omnipotence; arbitrary |
| **Heads in the Sand** | Consequences of thinking machines would be dreadful | Emotional, not rational |
| **Mathematical** | Gödel incompleteness — there are questions every machine must fail | Humans fail such questions too; the limit is not uniquely machine-like |
| **Consciousness** | A machine must *feel* to be thinking (Jefferson's Lister Oration) | Leads to solipsism; we accept by polite convention that other humans think |
| **Various Disabilities** | Machines can never be kind, fall in love, learn from experience, etc. | Based on scientific induction from a very limited sample of machines |
| **Lady Lovelace's** | "The Analytical Engine has no pretensions to originate anything" | The evidence available to Lovelace did not *preclude* the property; a universal machine could simulate a machine with it |
| **Nervous System Continuity** | Nervous system is not discrete-state; cannot be mimicked by digital computer | Interrogator cannot exploit this difference under imitation game conditions |
| **Informality of Behaviour** | Human conduct cannot be described by complete rules | Confuses "rules of conduct" with "laws of behaviour"; machines too behave in ways not predictable from observation |
| **ESP** | Telepathy would allow interrogators to detect the machine | Tighten the experimental protocol ("telepathy-proof room") |

## Lady Lovelace's Objection (Extended)

The 1948 "Intelligent Machinery" and the 1951 BBC talk both revisit Lady Lovelace's dictum: "The Analytical Engine can do whatever *we know how to order it* to perform." Turing's counter: there is no need to suppose that when we give it orders we know what the consequences will be. "If we give the machine a program which results in its doing something interesting which we had not anticipated, I should be inclined to say that the machine *had* originated something." The originality would lie with the machine, not merely with its programmer.

## Relationship to Other Concepts

- The learning approach Turing proposes as the positive path to passing the test is developed in [[learning-machines]].
- The mathematical objection (Gödel) anticipates the limits that would later be studied in [[scaling-laws]] — there is no free lunch at scale, only asymptotic improvement.
- Turing's 1950 prediction ("by end of the century") was both vindicated (chatbots now routinely fool humans in short exchanges) and complicated: the criterion proved insufficient — passing the test does not settle the question of genuine understanding.
- [[alignment]] in the modern sense — making AI helpful, honest, harmless — picks up where Turing left off: the question is no longer *whether* machines can behave intelligently but *how to make them do so safely*.
- [[ai-agentic-programming]] (Wang et al., 2025) represents the engineering realisation of Turing's goal: LLM-based agents that autonomously plan, execute, and adapt — behaviour that in 1950 would have constituted a clear pass.
