# CS329Z – AI Agent Engineering
# Chapter 5: Frameworks and Orchestration

> **Translation note:** This is an organised English translation of the supplied Arabic speech-to-text transcript. It follows the lecture's sequence and preserves its technical explanations, examples, demonstrations, and student questions. Obvious speech-recognition errors and repetitions have been lightly corrected where the intended meaning is clear. Product, library, model, and research names have been normalised where identifiable (including PyTorch, DSPy, LangGraph, Temporal, LangSmith, MLflow, Langfuse, OpenHands, and Terminal-Bench). Numerical results and research claims are presented as stated in the lecture and have not been independently fact-checked.

---

## 1. Lecture Overview and Learning Objectives

This is a practical lecture about **frameworks and orchestration**. The lecturer plans to write and run code during the session.

The opening comparison uses PyTorch to illustrate what a framework abstraction provides. If a developer implements backpropagation manually using only Python and NumPy, they must derive the gradients and calculate how each model weight should be updated. With PyTorch, the developer writes the forward pass and specifies how the operations produce the output, then calls `loss.backward()` to obtain gradients.

The underlying mathematics still exists and is important to understand. However, developers do not want to reimplement all of it for every model. Frameworks abstract away lower-level system details so that developers can focus on the task.

The course has generally been concerned with implementing and understanding those underlying details. This lecture takes the complementary perspective: understanding the abstractions and frameworks that make agent development easier.

The learning objectives are to:

1. Identify common frameworks used in agent engineering.
2. Connect framework abstractions to the underlying system designs discussed throughout the course.
3. Evaluate different tools for agent orchestration and reliability.
4. Understand what these tools can do and the trade-offs they introduce.

The lecture roadmap is:

- Agent engineering and the landscape of frameworks.
- Workflows, compound AI systems, and agent frameworks.
- Open-source agent harnesses.
- Orchestration, telemetry, and monitoring.
- Best practices and continuing challenges.

The lecturer has published the slides and a GitHub repository containing a Jupyter notebook. Students can run the notebook using an OpenRouter API key. The lecturer estimates that the demonstration should cost less than one US dollar, although actual cost depends on usage and model pricing.

---

## 2. The Three Pillars of AI Systems Engineering

The lecturer identifies three essential pillars of an AI system:

1. **The system:** The language model, compound AI system, or agent that is being built.
2. **The data:** Training data, prompts, demonstrations, human feedback, and other examples used to improve the system. In some cases, the system itself also generates data, such as through rollouts.
3. **Evaluation and metrics:** The criteria used to determine whether the system works. Examples include task success rate, exact match for information extraction, or an LLM-as-a-judge metric.

It is possible to assemble an agent without a carefully designed dataset or evaluation. However, properly engineering an AI system requires all three pillars.

This is an important theme throughout the lecture. A system should not be designed in isolation. Data and evaluation must influence the design and subsequent improvement of the system.

---

## 3. The Agency Spectrum: Models, Workflows, and Agents

The lecture presents a spectrum with three broad levels.

### 3.1 Models

At the left are individual models. A model is one component of a larger system.

### 3.2 Workflows and compound AI systems

In the middle are workflows or compound AI systems. These connect multiple model calls and other program operations to complete a task.

A workflow may include:

- Multiple calls to one or more models.
- Repeated steps or loops.
- Conditional branches.
- Routing to different models.
- Tool calls and ordinary program logic.

The defining characteristic is that **control flow is written in the program**. The developer specifies what happens and in what order. For example, the program may call one model three times, route one type of request to one model and another type to a different model, or execute a fixed sequence of operations.

The model is one component inside the larger program.

### 3.3 Agents

At the right are agents. Here, more of the control flow is delegated to the AI model.

The developer gives the model a task, but the model decides which tool to use, whether to call a function, or whether to invoke another model in order to complete the task.

The key distinction across the spectrum is therefore **where control flow resides**:

- Model: a component used by a larger system.
- Workflow: control flow is primarily specified in program code.
- Agent: the model makes more of the decisions about what action to take next.

### 3.4 Frameworks across the spectrum

The lecture maps several tools to these levels:

| Purpose | Examples mentioned |
|---|---|
| Calling models | OpenAI APIs, Anthropic APIs, LiteLLM |
| Building workflows and compound systems | DSPy, LangGraph |
| Building agents | DSPy, LangGraph, specialised agent libraries and harnesses |
| Reliability and long-running execution | Temporal |
| Monitoring and observability | LangChain ecosystem tools, MLflow, LangSmith, Langfuse |

These categories overlap. DSPy and LangGraph can be used to build both workflows and agents. The lecture will first focus on workflow frameworks, then agent harnesses, and finally reliability and monitoring.

The lecturer notes that these are not arbitrary GitHub projects. They are popular repositories and appear in industry job descriptions for agent-engineering roles.

### 3.5 Observability versus reliability

A student asks how observability differs from reliability.

The lecturer explains that the concepts overlap, but offers a practical distinction:

- **Observability** helps developers see what is happening. It exposes traces, inputs, outputs, and errors so that people can diagnose and fix problems.
- **Reliability tooling** includes observability but also helps systems recover. If a component fails, the system may retry or resume automatically so that the overall process can continue.

In short, observability shows a problem to the developer; reliability mechanisms can also respond to the problem automatically, with the developer reviewing what happened afterward.

---

## 4. DSPy: A Framework for Programming with Language Models

The lecturer begins with DSPy, noting a personal familiarity with the library from previous research work.

Three core concepts are introduced:

1. **Signatures:** Define the inputs and outputs expected from a language-model operation.
2. **Modules:** Define how a model performs inference using a signature, and allow signatures and program logic to be composed into callable components.
3. **Optimizers:** Improve prompts and, in some settings, model weights using data and evaluation metrics.

The lecture demonstrates these ideas through a small calendar application. The application exposes operations such as adding, deleting, and moving calendar events. This makes tool interactions visible rather than leaving the demonstration as plain text.

### 4.1 Signatures: Defining inputs and outputs

A DSPy signature specifies what goes into a model operation and what should come out.

A simple example defines:

- Input: `message`
- Output: `reply`

This represents a small conversational operation. The model receives a message and returns a reply.

The lecturer uses a basic `Predict` module to execute the signature. A message such as “Hello, how are you?” is passed in, and the model returns a reply.

The important point is that the signature defines the interface. The input and output fields in the result correspond to the fields declared in the signature.

### 4.2 Signatures for structured tasks

Signatures are particularly useful when the output must have a predictable structure.

For example, sentiment classification can be expressed as:

- Input: a message.
- Output: a sentiment label.

A plain text instruction may produce inconsistent formatting. One response might return `positive` in lowercase, while another returns `NEGATIVE` in uppercase.

The lecturer then demonstrates typed fields:

- `message`: a string.
- `sentiment`: one of the literal values `positive`, `negative`, or `neutral`.
- `confidence`: a floating-point number.

The signature can also constrain numerical values, for example by specifying a range.

The output is now structured, with a sentiment and a confidence score such as 0.98 or 0.90.

### 4.3 How does DSPy enforce a signature?

A student asks how DSPy ensures that the model follows the declared signature.

The lecturer explains that DSPy uses **adapters**. An adapter converts the signature into a prompt format that guides the model to produce the required structure.

For example, the adapter may ask for JSON or another defined format. DSPy then parses and validates the response.

The prompt can be inspected. It contains the input fields, instructions for the output fields, and the required response structure.

If the model does not follow the format, DSPy can try alternative adapters. The lecturer describes a chat-format adapter as the first attempt and a JSON adapter as a fallback. Custom adapters can also be added. If the output still cannot be parsed, an error is raised.

The conversion from a DSPy signature to the prompt is deterministic; it is not itself performed by another LLM.

### 4.4 Typed fields and optional values

The lecture moves from simple string-based signatures to class-based signatures.

An example extracts event details from an email. The email is the input, and the expected output includes:

- Event name.
- Date.
- Start time.
- Duration in minutes.

The fields use explicit types. Date and time values come from date/time types, while duration is numeric. The start time can include a hint such as using a 24-hour clock.

A field can also be optional. For example, `string | None` means that if the email does not contain a value, the model may return `None`.

DSPy uses the declared types to structure and parse the model's output.

### 4.5 What determines the information extracted?

A student asks whether the variable name is the only clue the model receives about what to extract, particularly if an email contains multiple dates.

The lecturer explains that the signature constrains what the model is asked to return. If the signature only asks for a date, the model is not expected to return unrelated information.

The field name and type provide some guidance. Adding a description gives the model more information about what belongs in that field.

For example, a field named `date` provides a basic hint, while a description can clarify which date to select if the email contains several.

The lecturer contrasts this constrained interface with an open-ended agent. A signature defines the required input and output contract rather than asking the model to decide freely what information might be useful.

### 4.6 Docstrings as instructions

A student asks whether a system prompt can provide additional instructions.

The lecturer explains that DSPy can use the function or class docstring as an instruction. For example:

> If multiple dates are present, choose the first date.

This allows the developer to describe task-specific behaviour alongside the signature.

Another student asks whether a docstring should be concise or detailed. The lecturer recommends including the essential requirements and allowing DSPy optimizers to improve the prompt further.

### 4.7 Example: Extracting an event from an email

The demonstration processes an email describing a meeting scheduled for Friday, 9 October, at 10:00 a.m.

The model extracts:

- Event name: meeting.
- Date: Friday, 9 October.
- Start time: 10:00.
- Duration: not specified.

The example illustrates how a typed signature turns an unstructured email into structured event data.

---

## 5. DSPy Modules and Reasoning Strategies

A signature defines the input/output contract. A module determines how the model performs the inference.

The lecturer compares the basic `Predict` module with a **Chain of Thought** module.

Using the same event-extraction signature, Chain of Thought adds an intermediate reasoning field. The model first produces reasoning about the email and then fills in the requested output fields.

The ordering matters: the reasoning output is generated before the final structured fields.

The lecturer also demonstrates a separate signature that selects an emoji for a calendar event. For example, given “dentist appointment,” the model chooses a tooth emoji.

### 5.1 Combining modules with Python logic

DSPy modules can be composed with ordinary Python code.

The lecturer defines a module called `UpdateCalendarFromEmail`. It combines:

- An event-extraction module.
- An emoji-selection module.
- Python control logic.
- A calendar SDK that exposes calendar operations.

The forward pass follows this sequence:

1. Receive an email.
2. Extract the event name, date, time, and duration.
3. Check whether the required fields are present.
4. If the event details are incomplete, return a result indicating that no event was found.
5. If an event is present, select an emoji.
6. Call the calendar SDK to add the event.
7. Return the created event and a status message.

If the email does not specify a duration, the demonstration assumes one hour.

The lecturer runs the module on two emails:

- An email containing a meeting. The event is added to the calendar.
- An email that contains no event. The module returns `None` and reports that no event was found.

The calendar is then inspected to confirm that the meeting was added.

This example illustrates a **workflow**: the developer explicitly writes the sequence of extraction, validation, emoji selection, and calendar execution.

---

## 6. DSPy Optimizers: Improving Prompts with Data and Metrics

The lecturer now turns to DSPy's optimizers, the part of the library with which they have the most research experience.

The motivating question is whether a smaller, locally runnable or open-weight model can perform the event-extraction task as well as a stronger hosted model.

### 6.1 Building a small evaluation dataset

The lecturer has prepared 50 synthetic emails that resemble realistic messages. Each email has a gold label containing the correct event details.

For evaluation, the event name is ignored. The system checks whether the following fields are correct:

- Date.
- Start time.
- Duration.

The examples are converted into `dspy.Example` objects so that DSPy can process them.

The dataset is divided into:

- 30 training examples.
- 20 test examples.

This preserves a held-out test set for measuring generalisation.

### 6.2 Defining an exact-match metric

The lecturer defines a DSPy metric that receives the gold answer and the model prediction.

It checks whether:

1. Predicted date equals the gold date.
2. Predicted start time equals the gold start time.
3. Predicted duration equals the gold duration.

The metric uses Python's `all()` function to return true only when every check succeeds. It is converted into a score of either 0 or 1.

DSPy metrics can also return textual feedback explaining what went wrong. This feedback is optional, but it can help an optimizer understand how to improve the prompt.

The evaluator is then run against the test set. It is configured with options such as the number of threads and whether to display a progress bar.

### 6.3 Comparing a strong model and a smaller model

The lecturer first evaluates a stronger model, identified in the transcript as GPT-5.4 Nano, and reports 100% accuracy on the test set.

The next experiment uses a smaller model, identified in the transcript as Gemma 3 12B, through OpenRouter.

With the initial instruction—essentially “extract the event details from the email”—the smaller model achieves 55% accuracy, correctly extracting all required fields for 11 of the 20 test emails.

### 6.4 Using an optimizer

The lecturer then runs a DSPy optimizer, identified in the transcript as GEPA, to improve the prompt.

The optimizer iterates, evaluates candidate instructions, and proposes prompt updates. The lecture does not go deeply into the optimization algorithm because a later lecture is dedicated to optimizers.

After optimization, the smaller model reaches 100% accuracy on the held-out test set in the demonstration.

The resulting prompt is more explicit. It tells the model that it receives one email, must extract the event, and must return the specified output fields in the required format.

The key observation is that the model weights have not been changed in this example. The prompt has been improved using the training data and evaluation metric.

The lecturer notes that the optimizer may require hundreds of model calls and potentially around one million tokens, depending on the configuration and budget. This is an upfront cost: once a good prompt is found, it can be reused for subsequent inference.

### 6.5 Avoiding overfitting

A student asks whether the optimizer overfits the evaluation set.

The lecturer clarifies that the optimizer in this demonstration uses the training set, while the reported 100% result is measured on the separate test set.

The prompt in this particular example does not include in-context examples, although some DSPy optimizers can use in-context learning.

The usual machine-learning discipline still applies:

- Separate training, development, and test data.
- Optimise using training data.
- Use development data for decisions where appropriate.
- Keep the test set held out for final evaluation.

A strong evaluation design is necessary to detect overfitting.

### 6.6 Caching and reproducibility

A student asks whether running the optimizer again produces the same prompt.

The lecturer explains that DSPy caches model calls. If the same inputs and hyperparameters are used, cached outputs can be reused. The cache is stored locally.

Without the cache, model outputs may vary, and a new optimization run may produce a different prompt.

### 6.7 Can optimized prompts look strange?

A student asks whether optimization can produce unusual or seemingly random wording.

The lecturer recalls an earlier example in which an optimizer produced an unusual science-fiction-style instruction—something like telling the model that it was a Starfleet captain—and this unexpectedly improved mathematical performance.

The lecturer says such behaviour was more common in earlier experiments and is less noticeable with newer models, but unusual prompts are still possible.

The important safeguard is to ensure that the metric measures the actual task. A strange prompt that performs well on a meaningful, robust evaluation may be acceptable. A prompt that exploits a weak or gameable metric is not.

### 6.8 What model does the optimizer use?

A student asks which model performs the optimization. The lecturer explains that the developer chooses a teacher model. In the demonstration, GPT-5.4 Nano is used as the optimizer's model.

---

## 7. Building an Agent with DSPy

So far, the lecturer has demonstrated workflows in which Python code explicitly controls the sequence of operations.

DSPy can also build agents in which the model decides how to use tools.

The lecture revisits the **ReAct** agent architecture introduced earlier in the course. DSPy provides ReAct as a module.

The example uses a broad signature:

- Input: a request.
- Output: a summary.

The lecturer provides a set of tools from the small calendar application. Each tool is a callable function with its own input and output interface.

A DSPy ReAct agent can then be created with a small amount of code by supplying the signature and tools.

The demonstration request is:

> Schedule a 30-minute coffee meeting with John on the afternoon of 7 October, after my lectures, and add a book emoji to all my lectures.

The agent performs several tool calls, then returns a summary stating that it added the book emoji to the lectures and scheduled the coffee meeting. The lecturer checks the calendar and confirms the changes.

This differs from the earlier workflow:

- In the workflow, the developer writes the sequence of operations.
- In the ReAct agent, the model decides which tools to call and in what order.

---

## 8. Recursive Language Models and Long Contexts in DSPy

The lecturer briefly revisits **Recursive Language Models (RLMs)**, previously discussed in the lecture on language models.

The demonstration loads approximately 50 emails, combines them into a large text input, and asks:

> What events are taking place in the Gates building, and on which dates?

The lecturer explains that the model does not necessarily read every email directly into its own context. Instead, it receives a variable such as `inbox` and has access to a code-execution environment.

It can inspect that variable programmatically, perhaps using a search similar to `grep` to find occurrences of “Gates,” and then examine the relevant portions.

The lecture describes this as creating a REPL-like environment in which the prompt or large input is represented as a variable and the model can use tools to inspect it.

The same technique could be extended to much larger collections, potentially millions of emails, without placing every email directly into the model's context at once.

---

## 9. DSPy Summary

The lecturer summarises DSPy as follows:

- **Signatures** define input and output contracts.
- **Modules** compose those contracts and determine how inference is performed.
- Examples include `Predict`, `ChainOfThought`, and `BestOfN`.
- **Optimizers** improve prompts and, where model-weight access is available, can also support weight optimisation using data and metrics.
- Built-in modules such as `dspy.ReAct` and `dspy.RLM` support agentic behaviour and long-context workflows.

DSPy makes data and evaluation explicit when optimizing a system. Even when developers improve a system manually, they still need suitable data and metrics to decide whether the changes help.

---

## 10. LangGraph: Workflows as Stateful Graphs

The lecture next introduces LangGraph.

LangGraph represents a workflow as a graph with shared state.

### 10.1 The main concepts

A LangGraph application is built from:

1. **State:** A shared workspace containing the variables used throughout the graph.
2. **Nodes:** Functions that read from and write to the shared state.
3. **Edges:** Connections that define which node executes next.
4. **Conditional edges:** Branches that choose the next node based on the current state.
5. **Start and end points:** Define where execution begins and where it terminates.

A node may read values from the state, perform an operation, and return updates. The graph framework applies those updates to the shared state.

### 10.2 A simple extraction graph

The lecturer rewrites the earlier email-event extraction example in LangGraph.

The structured event contains:

- Event name.
- Date.
- Start time.
- Duration.

A language model is configured to return structured output matching the event schema.

The graph state contains:

- The email.
- The extracted event details.

An extraction node receives the state, reads the email, invokes the structured-output model, and returns the extracted details.

The graph is then built by:

1. Creating a state-graph builder.
2. Adding the extraction node.
3. Connecting the start point to the extraction node.
4. Connecting the extraction node to the end point.
5. Compiling the graph.

The resulting graph is deliberately simple: every execution follows the same path from start to extraction to end.

When the graph is invoked with an email describing a meeting, it returns the original email together with the extracted event details in the shared state.

### 10.3 Why represent a workflow as a graph?

A student asks what the graph representation provides.

The lecturer explains that the graph structure makes control flow explicit and supports features such as:

- Retrying individual nodes.
- Observing execution.
- Modelling state machines.
- Building more complex conditional flows.
- Supporting distributed computation, where different nodes may execute on different machines.

The lecturer also clarifies that the end user does not need to construct or interact with the graph. The developer defines it; the user simply supplies a request and receives the result.

---

## 11. Conditional Edges in LangGraph

The lecturer extends the calendar workflow with conditional control flow.

The graph has a state containing the extracted event details and the selected emoji.

It includes nodes for:

1. Extracting the event.
2. Selecting an emoji.
3. Adding the event to the calendar.

A routing function receives the state and returns the name of the next node.

Its logic is:

- If the state contains a valid event name, date, and start time, route to emoji selection.
- If no event was found, route directly to the end.

If an event exists, the graph then proceeds from emoji selection to calendar insertion, and finally to the end.

The resulting state machine is:

- Start → Extract.
- Extract → either Select Emoji or End.
- Select Emoji → Add to Calendar.
- Add to Calendar → End.

The lecturer runs the graph with a confirmed dentist appointment. The agent selects an emoji and adds the appointment to the calendar.

An email about OpenRouter credits is then tested. The extraction may return some text, but the conditional graph does not add a calendar event because the required event details are not present.

### 11.1 DSPy versus LangGraph

A student asks about the fundamental difference between DSPy and LangGraph, particularly whether LangGraph is better at context management because it uses graphs.

The lecturer gives this distinction:

- **DSPy** is centred on programming model interactions and control flow in Python, defining signatures and improving prompts with optimizers.
- **LangGraph** is centred on building and orchestrating explicit graphs with state, nodes, and edges.

The two can be combined. For example, a DSPy module can be called from a LangGraph node.

They address overlapping problems, but developers may choose one or both depending on their design requirements and preferences.

### 11.2 Building an agent in LangGraph

The lecturer demonstrates that an agent can also be created with a small amount of code using a `create_agent` function from the LangChain ecosystem.

The developer supplies:

- The language model.
- The available tools.

The resulting agent follows a model–tool loop. The model decides whether to call a tool, receives the result, and continues until it decides to finish.

The example asks the agent to delay a coffee meeting with John by 30 minutes. The agent performs the necessary calendar operations, reports the action, and the lecturer checks that the meeting has moved from 3:30 to 4:00.

### 11.3 Different models for different nodes

A student asks whether different nodes can use different language models.

The lecturer confirms that nodes contain ordinary code, so each node can invoke whichever model or models are appropriate.

### 11.4 Large-scale processing and structured outputs

A student asks which framework is preferable for a large data-processing project that needs consistent structured output.

The lecturer says both DSPy and LangGraph can handle structured output well. A reason to choose LangGraph may be the need to orchestrate a large, distributed, parallel graph.

Another possible design is to use DSPy inside LangGraph: DSPy can optimize model prompts, while LangGraph manages the larger orchestration.

The lecturer also confirms that LangGraph can use Chain-of-Thought-style reasoning and that more complex agent designs can go beyond a simple model–tool loop. The lecture mentions a package referred to as “Deep Agents” as an example, while noting that the lecturer does not cover its details.

### 11.5 LangGraph summary

- LangGraph maintains shared state across a graph.
- Nodes read from and write to that state.
- Edges define control flow.
- Conditional edges support branching.
- Built-in utilities can create agents.
- LangGraph and DSPy can solve similar problems or be combined.

---

## 12. Agent Harnesses: What Makes an Agent Work?

The lecture now moves from workflow frameworks to open-source agent harnesses.

An **agent harness** is the surrounding system that makes an LLM function as an agent.

It includes components such as:

- Planning and reasoning loops.
- Memory and context management.
- Tool definitions and execution.
- Handling tool results.
- Interaction with the external environment.

The harness is everything built around the LLM to make the agent operate, apart from the external environment itself.

The lecturer emphasises that harnesses contain many design choices. Examples include:

- Which tools are exposed to the model.
- How memory is stored.
- How context is assembled.
- How tool execution works.
- How tool results are inserted back into context.
- How the agent interacts with the user.
- How failures and permissions are handled.

Different harnesses make different trade-offs between task success, cost, latency, and user control. The right balance depends on the use case. For example, user interaction is central to an interactive coding assistant such as Claude Code, while a task-solving agent may operate with much less user involvement.

---

## 13. Examples of Open-Source Agent Harnesses

### 13.1 Mini-SWE-Agent

Mini-SWE-Agent is presented as a deliberately simple harness.

Its design includes:

- A very small tool set, essentially Bash.
- A context history built by appending everything the agent observes.
- Tool calls and file contents added directly to the context.
- Execution through `subprocess.run`.

Each command runs in a fresh terminal process rather than maintaining a persistent interactive shell.

This simplicity avoids some of the complexity involved in managing persistent terminal state or elaborate Docker-based environments.

The lecturer uses it as an example of how little infrastructure may be needed for a simple agent.

### 13.2 OpenHands

OpenHands uses a more elaborate event-based approach.

Instead of treating the conversation as only a simple linear history, it stores each step as an event and reconstructs the context from the event history.

It maintains a persistent terminal, in contrast to Mini-SWE-Agent's fresh process for each command.

It also includes different mechanisms for stopping or handling the agent when it is failing.

The event history provides a richer representation of what happened during execution.

### 13.3 Pi Agent

Pi Agent is another relatively simple design.

The lecturer highlights several characteristics:

- Only four tool calls.
- No permission system in the described setup.
- Context history stored as a tree rather than a simple list.

The example illustrates that even small harnesses can make different design decisions about tools, permissions, and history.

### 13.4 OpenClaw

The lecture also mentions OpenClaw, described as a popular self-hosted agent used by people outside the immediate AI-engineering community.

The lecturer highlights several distinctive design choices:

- It runs on the user's own machine.
- It wakes itself periodically, approximately every 30 minutes.
- It operates as a long-running process that repeatedly returns to a main agent.
- It builds an identity from Markdown files.
- It stores memories overnight.

The point is not that one of these designs is universally best. Rather, each harness reflects a different set of choices about autonomy, memory, execution, and interaction.

### 13.5 Harness design affects performance

The lecturer refers to Terminal-Bench, an evaluation of agents working in terminal environments.

The reported results show that success rates vary depending on both the model and the harness. Models such as Pi, Codex, and Claude Code can perform differently depending on the surrounding system.

Therefore, evaluating a model alone is not enough. The complete agent system—including its harness—must be evaluated.

### 13.6 Meta-harnesses

The lecture introduces a research idea called a **meta-harness**.

The central idea is that an LLM can write or construct its own harness to improve performance on a particular class of tasks.

For example, if the goal is to build an agent for scientific coding, the system can be given scientific benchmarks and asked to create tools that would help with chemistry or other scientific workflows.

The lecture reports that experiments on Terminal-Bench 2 show that a harness can evolve to improve performance on the target tasks.

The lecturer cautions that comparisons with general-purpose systems such as Claude Code may not be entirely fair. A meta-harness may be optimised specifically for the benchmark, whereas Claude Code is intended to perform well across a much wider range of tasks.

The result is presented as an interesting research direction rather than a definitive comparison.

### 13.7 Implications for student projects

The lecturer connects harness design to the first homework assignment. Students will build an agent harness and should think about:

- How context is managed.
- Which tools should be available.
- How memory is handled.
- How tool results are returned to the model.
- How the agent should behave when something fails.

Some required tools will be specified, but students will make additional design decisions.

A student asks whether tools can use a cloud subscription rather than individual API calls. The lecturer says this is possible in some setups—for example, Claude Code uses a user's subscription—but warns that third-party tools that reuse subscription access may violate a provider's terms of service. Students should read and follow the relevant terms.

---

## 14. Why Orchestration and Telemetry Matter

The lecturer shows a graph relating the release of LLMs to the length of tasks they can solve.

The important observation is that models are increasingly capable of handling longer tasks. The vertical axis in the cited graph represents human time, not model execution time.

As agents take on longer tasks, they must operate for longer periods. The supporting infrastructure therefore needs to be reliable.

If the machine running an agent fails, a long-running task may be lost unless the system has suitable persistence and recovery mechanisms.

Long-running agent systems need:

- Reliable execution infrastructure.
- Logs and traces.
- Monitoring and observability.
- Error handling.
- Recovery and retry mechanisms.

These are established software-engineering practices being applied to agent engineering.

---

## 15. Temporal: Reliable Long-Running Workflows

The lecturer introduces **Temporal** as a framework for reliable workflow execution.

The architecture separates application code from the Temporal server.

### 15.1 Activities and workflows

- **Activities** are functional units of work that can fail.
- **Workflows** connect activities into a larger sequence.
- **Workers** execute activities and workflows.
- The **Temporal server** manages task queues and records execution history and state.

Workers poll task queues and execute the work assigned to them. Activities and workflows can have their own workers.

The server maintains the execution history and state, allowing work to be retried or resumed.

### 15.2 Demonstration: retrying a failed calendar operation

The lecturer has rewritten the calendar example using Temporal.

A local Temporal server is opened through its web interface, using `localhost:8233`.

The demonstration includes an intentionally unreliable worker. For example, the emoji-selection operation may fail intermittently.

The Temporal interface shows a workflow in which:

1. Event extraction succeeds.
2. Emoji selection fails.
3. The operation is retried three times.
4. The workflow eventually succeeds.
5. The event is added to the calendar.

The lecturer notes that the workflow takes approximately two seconds in the example.

The Temporal interface exposes:

- The sequence of events.
- Timestamps.
- Retry attempts.
- The execution history.
- The point at which each operation succeeded or failed.

This makes it easier to diagnose problems in long-running workflows. Temporal also provides retry mechanisms that help the overall system recover from individual failures.

The lecturer recommends exploring the repository and code, although the full Temporal code demonstration is skipped because of time.

---

## 16. Observability and Telemetry Tools

The lecture briefly surveys tools for inspecting and monitoring AI systems.

### 16.1 MLflow

MLflow can display information about model and workflow execution, including inputs and outputs. Developers can inspect what actually ran.

### 16.2 LangSmith

LangSmith is associated with the LangChain and LangGraph ecosystem.

It can help developers inspect:

- Execution traces.
- Inputs and outputs.
- Token usage.
- Latency.
- Evaluation scores.

It is particularly useful for understanding and debugging LangGraph applications.

### 16.3 Langfuse

Langfuse is another observability and tracing framework.

The lecture highlights its use for monitoring system reliability over time and measuring cost.

### 16.4 The purpose of observability

These tools help developers look behind the scenes and understand what is happening inside an AI system.

The lecturer summarises the distinction:

- Orchestration helps keep agents reliable.
- Monitoring and observability help developers inspect and debug them.

The same software-engineering practices used in conventional distributed systems—logging, tracing, retries, persistent execution, and monitoring—are important in agent engineering.

---

## 17. Best Practices for Agent Engineering

### 17.1 Keep the design simple

The first recommendation is not to build an agent automatically for every task.

A workflow or compound AI system may be more appropriate.

Workflows are often more reliable and easier to debug because the developer controls the sequence of operations.

For example:

- “Add all relevant emails to my calendar” may be a well-defined workflow.
- “Build an assistant that manages my calendar” is more open-ended and may require an agent.

The right choice depends on the task and the number of steps involved.

Sometimes the best solution may be a single model trained or tuned for a specific task. Information extraction is an example. If a model can be trained to extract information reliably from a document, a complex multi-stage workflow may not be necessary.

The design should match the problem rather than defaulting to the most sophisticated architecture.

### 17.2 Make failures observable and recoverable

The system should record:

- Model calls.
- Tool calls.
- State changes.
- Errors.
- Relevant outputs.

Developers should also define:

- Timeouts.
- Retry limits.
- Execution budgets.
- Logging and diagnostic information.

The lecturer uses Claude Code as an example. If a tool call or generated code fails, the error can be returned to the model so it can try again.

This makes failures recoverable rather than treating every failed operation as the end of the task.

### 17.3 Meta-agents for monitoring

The lecture introduces **Shepherd** as a research example of a meta-agent that monitors another agent.

The task agent may make a tool call that contains a bug. A monitoring agent can intercept the failure and decide to:

- Ask the task agent to retry.
- Branch to another approach.
- Apply another corrective action.

The lecturer describes this as a monitoring layer implemented by another agent.

The reported benchmark comparisons suggest that adding this meta-agent can improve performance over running the task agent without such monitoring.

### 17.4 Build evaluations early

The lecturer considers evaluation one of the most important parts of AI-system engineering.

Evaluation enables improvement. In the earlier DSPy example, the developer could optimise the prompt because they had:

- A labelled dataset.
- A clearly defined exact-match metric.
- A held-out test set.

Without a meaningful evaluation, system development becomes guesswork.

The lecturer strongly recommends that students think carefully about evaluation when preparing project proposals. Building a good evaluation should be one of the first activities in a project.

A good evaluation allows developers to test hypotheses and determine whether a design change actually helps.

### 17.5 Choose metrics carefully

Accuracy may be an obvious metric, but other measures can be equally important:

- Cost.
- Latency.
- Reliability.
- User experience.
- Task completion.
- Quality of the result.

For user-facing systems, latency may be especially important.

Evaluation should include:

- Representative examples.
- Diverse cases.
- Edge cases.
- Failure scenarios.
- Difficult situations that challenge the system.

Testing only the ideal path can lead to poor design decisions because real systems do not always receive ideal inputs or experience ideal execution conditions.

### 17.6 Evaluate the actual application domain

The lecturer warns against optimising only for popular public benchmarks.

If a project is building a calendar assistant, the evaluation should test calendar tasks. It should not focus on a benchmark such as Sweep Bench simply because many companies report results on it.

The benchmark must reflect the actual intended use case.

There is an exception: if the project is building a general-purpose coding agent, then general coding-agent benchmarks are relevant because they measure the intended capability.

For a specialised application, however, the team should build an evaluation tailored to its domain.

---

## 18. Limitations and Continuing Challenges

### 18.1 Abstractions hide underlying system details

Frameworks make development easier, but they can also distance developers from the underlying system.

The PyTorch example illustrates this: someone can build a neural network without understanding backpropagation, but understanding the underlying mathematics can help them build better systems and diagnose problems.

Similarly, developers can use DSPy, LangGraph, or other frameworks without understanding every detail of agent execution. However, the course aims to provide that deeper understanding.

The lecturer recommends understanding what the framework is doing rather than treating it as magic.

### 18.2 Debugging complex compound systems

When a system contains many model calls and tools, identifying the source of a failure becomes difficult.

A workflow with 12 or 100 connected model calls can fail for many reasons.

Developers should inspect execution traces and use observability tools to identify where the problem originated.

They may also use monitoring agents to help diagnose failures.

### 18.3 External dependencies and maintenance

Building on a framework introduces dependencies on external libraries.

These libraries require maintenance and may change over time.

The lecturer notes that the frameworks discussed are actively maintained, but developers should still consider long-term sustainability:

- Will the library continue to exist?
- Will it remain actively maintained?
- Will it still be suitable in five or ten years?
- Can the system be maintained if the library changes or disappears?

Framework choice is therefore also a long-term engineering decision.

### 18.4 Understand what the framework is doing

The lecturer refers to a blog post about framework limitations with the title “Show Me the Prompt.”

The underlying message is that developers should inspect the prompts and execution details produced by their frameworks.

If a framework performs sophisticated operations behind the scenes, developers should understand what is actually happening.

---

## 19. The Agent Engineering Development Cycle

The lecture closes by describing agent engineering as an iterative cycle:

1. **Build** the agent or workflow.
2. **Run** it on relevant tasks.
3. **Evaluate** its performance.
4. **Improve** the design.
5. Repeat.

The first system built should not automatically be the system released.

The lecturer's final recommendations are:

- Start with a simple design.
- Justify every additional layer of complexity.
- Design explicitly for failure and recovery.
- Use reliability tools such as Temporal where appropriate.
- Use evidence and evaluation to measure quality, cost, and latency.
- Make design decisions based on evaluation results.
- Understand how the system works so that failures can be diagnosed at the correct level.

The course's central theme remains that effective agent engineering requires understanding the system, not merely assembling libraries.

---

## 20. Key Takeaways

1. **AI-system engineering has three pillars:** system, data, and evaluation.
2. **Agency exists on a spectrum:** models are components, workflows use program-defined control flow, and agents delegate more control decisions to the model.
3. **Frameworks provide different abstractions:** DSPy focuses on signatures, modules, and optimization; LangGraph focuses on shared state, nodes, and graph-based control flow.
4. **DSPy signatures define contracts:** they specify typed inputs and outputs and help produce structured model responses.
5. **DSPy modules compose model operations:** `Predict`, Chain of Thought, and ReAct support different inference strategies.
6. **DSPy optimizers improve prompts using data and metrics:** optimization must use proper training and test separation to avoid overfitting.
7. **DSPy can build workflows and agents:** Python can explicitly control a workflow, or a ReAct module can decide which tools to call.
8. **RLMs can work with large inputs programmatically:** the model can inspect data through a code environment rather than loading every item into its context.
9. **LangGraph represents workflows as graphs:** shared state, nodes, edges, and conditional routing make control flow explicit.
10. **DSPy and LangGraph can be combined:** DSPy can provide optimised model calls inside a LangGraph node.
11. **An agent harness shapes agent behaviour:** tool access, context management, memory, execution, and interaction design all affect performance.
12. **There is no single best harness:** Mini-SWE-Agent, OpenHands, Pi Agent, and OpenClaw make different trade-offs.
13. **The harness affects benchmark performance:** evaluate the complete agent system, not just the underlying model.
14. **Meta-harnesses are an emerging research direction:** models can construct or improve their own harnesses for particular tasks.
15. **Long-running agents need orchestration:** Temporal provides persistent workflow history, task queues, workers, retries, and recovery.
16. **Observability is essential:** MLflow, LangSmith, and Langfuse help inspect traces, outputs, token usage, latency, and cost.
17. **Prefer the simplest architecture that works:** a deterministic workflow or specialised model may be better than an autonomous agent.
18. **Failures should be observable and recoverable:** log model calls, tool calls, state changes, errors, and retries.
19. **Evaluation should be designed early:** metrics and datasets should reflect the actual application domain.
20. **Agent engineering is iterative:** build, run, evaluate, improve, and repeat.

---

## 21. Terminology Reference

| Term | Meaning |
|---|---|
| AI-system engineering | Building an AI system while considering its model, data, evaluation, and operational requirements |
| Agency spectrum | The continuum from model components through workflows to autonomous agents |
| Compound AI system | A system combining models, tools, and program logic |
| Workflow | A sequence or graph of operations whose control flow is primarily defined by code |
| Agent | A system in which the model decides among actions and tool calls to pursue a task |
| DSPy | A framework for programming and optimizing language-model systems |
| Signature | A definition of a model operation's inputs and outputs |
| Module | A composable DSPy component that implements an inference strategy |
| Adapter | A component that converts DSPy signatures into prompt and output formats |
| Optimizer | A component that improves prompts or other program parameters using data and metrics |
| Docstring | A documentation string that can provide task instructions to a DSPy module |
| ReAct | An agent pattern that interleaves reasoning and actions |
| RLM | Recursive Language Model; a method for working with large inputs through programmatic inspection |
| LangGraph | A framework for orchestrating stateful workflows and agents as graphs |
| State | Shared data available across a LangGraph execution |
| Node | A function that reads and/or updates graph state |
| Edge | A connection defining the next execution step |
| Conditional edge | An edge selected according to a routing function or condition |
| Agent harness | The surrounding runtime and infrastructure that enables an LLM to operate as an agent |
| Mini-SWE-Agent | A deliberately minimal software-engineering agent harness |
| OpenHands | An agent system with event-based history and persistent execution capabilities |
| Pi Agent | A lightweight agent harness with a small tool set and tree-based history |
| OpenClaw | A self-hosted agent design with periodic execution and file-based identity and memory |
| Meta-harness | A system in which an agent or model constructs or improves an agent harness |
| Terminal-Bench | A benchmark for evaluating agents on terminal-based tasks |
| Orchestration | Coordinating multiple tasks, tools, models, and execution steps |
| Telemetry | Data collected about system execution, performance, and behaviour |
| Temporal | A workflow platform supporting durable execution, task queues, history, and retries |
| Activity | A unit of work executed by a Temporal worker |
| Worker | A process that executes workflow or activity tasks |
| Observability | The ability to inspect system behaviour through logs, traces, metrics, and outputs |
| MLflow | A platform that supports ML experiment tracking and related observability |
| LangSmith | Observability and evaluation tooling associated with the LangChain ecosystem |
| Langfuse | An LLM observability platform for tracing, cost, and performance monitoring |
| Meta-agent | An agent that supervises, monitors, or assists another agent |
| Exact match | A metric that requires all specified output fields to match the reference exactly |

---

## 22. Closing

This lecture moves from the abstractions used to build model workflows to the frameworks and infrastructure needed to operate agents reliably.

DSPy demonstrates how signatures, modules, and optimizers can make model programming more systematic. LangGraph provides a graph-based way to manage shared state and explicit control flow. Agent harnesses show how different decisions about tools, context, memory, and execution produce different agent behaviours. Temporal and observability tools address the operational requirements of long-running systems.

The central engineering lesson is to begin with the simplest design that meets the task, build a meaningful evaluation, make failures visible and recoverable, and improve the system through repeated measurement.
