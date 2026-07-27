# Multitude of Workers

**Source:** Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub. Chapter: Multitude of Workers.

Multitude of Workers is Fernandez's architectural philosophy and naming convention for AI components: rather than building one large, general AI system, developers should design a population of small, focused, specialized "workers," each responsible for exactly one well-defined task. Each worker is an independent, reusable software component with its own system prompt, functions, and data interface.

> "I like to think of my AI components as little, almost-human virtual 'workers' that can be seamlessly integrated into my application logic to perform specific tasks or make complex decisions. The idea is to purposely humanize the LLM's capabilities, so that nobody gets *too* excited and assigns them magical qualities that they do not possess." — Fernandez, 2024

## The Worker Mental Model

The deliberate humanization serves a practical purpose: it sets appropriate expectations. Workers are reliable, focused, and bounded:
- They don't get distracted or call in sick.
- They follow their instructions consistently.
- If correctly programmed, they do not make mistakes *within their defined scope*.
- They do *not* spontaneously do things in different ways than instructed.

This framing guards against over-engineering (assigning too many responsibilities to one worker) and over-reliance (expecting workers to handle cases outside their prompt's scope).

## Workers as Independent Reusable Components

The key design principle is modularity: each AI worker is a software component with a clear interface, not a monolithic agent with unbounded capabilities.

Workers communicate via plain language messages — instructions in, results out — making them loosely coupled in the same way object-oriented systems communicate via messages. The analogy to microservices is direct:

| Microservices | AI Workers |
|---|---|
| Independent deployable services | Independent AI components |
| Well-defined APIs | Clear system prompts + function signatures |
| Focused on business capabilities | Focused on specific cognitive tasks |
| Communicate via structured data formats | Communicate via natural language messages |
| Separately scalable | Each worker can use a different model tier |

The key difference: workers communicate via natural language, not structured data — and they can be implemented as standalone components within a single application rather than as separate services.

## Composability and Orchestration

Workers are composed into larger workflows through three mechanisms:

**Sequential chaining:** The output of one worker feeds directly into the next. A `TextCleanupWorker` → `LanguageDetectionWorker` → `SentimentAnalysisWorker` pipeline processes text through focused steps, each building on the last.

**Parallel processing:** Independent workers process the same input concurrently, then outputs are merged. Reduces total latency for tasks where subtasks don't depend on each other.

**Ensemble techniques:** Multiple workers independently process the same input using different models or prompts. A majority vote or aggregation determines the final output. Especially valuable when different parts of the pipeline benefit from different models.

## The Process Manager Pattern

A specialized worker can function as a **Process Manager** (from Gregor Hohpe's *Enterprise Integration Patterns*): an orchestrating worker that:
1. Receives a trigger message (the initial request)
2. Maintains state as a conversation transcript
3. Calls subsidiary tools/workers sequentially or in parallel as needed
4. Determines next steps based on intermediate results
5. Calls a `finished` function when complete

This is the AI analogue of a workflow engine: the worker maintains the state machine for a complex business process, routing through sub-functions based on what it learns at each step.

*Implementation recommendation:* Store trigger messages as database-backed objects with unique primary keys. This provides audit logging, state persistence across failures, and the ability to resume interrupted processes.

## Dynamic Selection

Workers can be selected dynamically at runtime based on input classification. A `QueryClassifierWorker` (using a small, fast model like Mixtral 8x7B-instruct) categorizes the incoming query, then the application routes to the appropriate specialized worker:

- `GreetingWorker` for casual openers
- `ProductInquiryWorker` for product questions
- `OrderStatusWorker` for order tracking

*Design guidance:* Resist the temptation to build one large worker with many functions. The name "Multitude of Workers" is intentional — specialization at the worker level produces better results than generalization within a single worker.

## Combining with Traditional NLP

Not every sub-task in a pipeline needs an LLM. Traditional NLP techniques (topic modeling, clustering, classification) can handle preprocessing and organization tasks more cheaply; LLMs then apply their generation and comprehension strengths to the refined input. The hybrid approach optimizes cost and performance by matching the right tool to each task.

## Relationship

- Multitude of Workers is Fernandez's framing of what Osmani (2026) calls [[sub-agents]]. Both emphasize specialization, independence, and composability. Fernandez's framing foregrounds the *application architecture* perspective (workers as software components); Osmani's framing foregrounds the *orchestration and verification* perspective (the maker/checker split, worktrees, token cost).
- Workers as Process Managers implement the [[agentic-design-patterns]] Planning and Multi-Agent patterns (Gulli, 2025) at the application level.
- The dynamic selection mechanism is Gulli's Routing pattern applied to worker selection.
- The ensemble technique connects to [[sub-agents]]: the maker/checker split is a two-worker ensemble where the checker evaluates the maker's output.
- Workers use [[tool-use]] (function calling) to invoke external APIs, databases, and services — tool use is how a worker extends its capabilities beyond text generation.
- Each worker has its own system directive — a focused version of [[prompt-engineering]] and [[narrow-the-path]] applied at the component level.
