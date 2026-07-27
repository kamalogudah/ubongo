# Tool Use

**Source:** Fernandez, O. (2024). *Patterns of Application Development Using AI.* Leanpub. Chapter: Tool Use; also Gulli, A. (2025). *Agentic Design Patterns*, Ch. 5 (Tool Use pattern).

Tool use (also called function calling) is the capability that allows a language model to invoke external functions, APIs, databases, or services during its generation process. Rather than being limited to outputting text from trained knowledge, a tool-using LLM can select and execute tools based on the user's request, receive results, and incorporate those results into its response.

> "Tool use, also known as function calling, is a technique that allows developers to specify a list of functions that an LLM can interact with during the generation process. By providing the LLM with access to these tools, developers can extend the model's capabilities and enable it to perform tasks that require external knowledge or actions." — Fernandez, 2024

## The Tool Use Workflow

### 1. Include Function Definitions in Request Context
The developer provides a list of available functions as part of each API request, typically in JSON Schema format. Each definition specifies:
- **Name** — how the model references the tool
- **Description** — what the tool does (critical: the model selects tools based on descriptions)
- **Parameters** — input schema with types, enums, and constraints

Function definition syntax is model-specific (Claude vs. GPT use slightly different schema formats).

### 2. Dynamic Tool Selection
The model analyzes the user's input and selects the appropriate tool(s) based on description matching and reasoning. Tool selection can be:
- **Dynamic** — the model decides which tool(s) to call
- **Explicit** — the developer forces a specific tool call (`tool_choice` parameter)

### 3. Execution
The developer's application code receives the model's tool call request (function name + arguments), executes the function, and returns the result. The model never directly executes code — it specifies what to call; the application decides whether and how to execute it.

### 4. Optional Continuation
The tool result can be fed back into the model (along with the original conversation) to generate a final natural language response that incorporates the tool's output. In some architectures, the function result alone is the final output (structured data generation).

## Why Tool Use Enables [[rag|RAG]]

Fernandez notes that tool use makes RAG dramatically easier to implement. Without tool use, a RAG pipeline requires the developer to decide when to retrieve and inject the results manually. With tool use, the model can invoke a `search_knowledge_base` function itself when it determines external knowledge is needed, making retrieval a model-controlled decision rather than a developer-hardcoded step.

## Applications

| Application | How tool use helps |
|---|---|
| **Chatbots / virtual assistants** | Retrieve information from databases, execute API calls, update CRM records |
| **Data analysis** | Connect to data analysis libraries; run computations; generate data-driven insights |
| **Search and information retrieval** | Query vector databases, search engines, or document stores |
| **External service integration** | Call weather APIs, translation services, calendar systems, payment processors |
| **Structured data generation** | Use function definitions as a schema to force the model to produce structured JSON output (bypassing natural language generation entirely) |

## Structured Output via Tool Use

A non-obvious application: by defining a function with a strict parameter schema and setting `tool_choice` to force its invocation, developers can use tool use as a structured output mechanism — the model "calls" the function with the desired data as parameters, and the developer reads the arguments rather than parsing free text. This is more reliable than instructing the model to "output JSON."

## Tool Use in the [[multitude-of-workers|Multitude of Workers]] Architecture

In Fernandez's application architecture, each AI worker has access to a set of functions that represent its action capabilities. The `AccountManager` worker can call:
- `edit_subscription` — modify user subscription tier
- `search_kb` — query the Olympia knowledge base for policy guidance
- `notify_human_administrator` — escalate to human review
- `finished` — signal process completion and persist state

The worker's system prompt defines what the functions do and when to use them; the developer registers the function implementations; the model selects which to call based on the conversation.

## Relationship

- Tool use is the mechanism by which [[compound-ai-systems|compound AI system]] components connect: the Retriever, the Classifier, and external APIs are all accessible via tool use from the Generator.
- In [[agentic-design-patterns]] (Gulli, 2025), Tool Use is one of seven core workflow patterns (Ch. 5) — the pattern that elevates a Level 0 Core Reasoning Engine to a Level 1 Connected Problem-Solver.
- [[rag|RAG]] and tool use are deeply related: modern RAG implementations expose retrieval as a tool the model can call, making the model an active participant in deciding when to retrieve rather than a passive recipient of pre-retrieved context.
- In [[multitude-of-workers]] architecture, every worker's capabilities are defined by its function set — tool use is the mechanism that gives workers agency beyond text generation.
- The [[react-pattern]] (Reason + Act) is the reasoning loop inside which tool use happens: the model reasons about the task, selects a tool (Act), observes the result, and reasons again.
