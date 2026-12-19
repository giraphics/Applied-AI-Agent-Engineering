# CS329Z – Chapter 6: Agent Design Patterns and Scaffolds

## Chapter overview

This lecture examines recurring design patterns for building AI workflows and agents. It reviews the distinction between workflows and agents, introduces five workflow patterns, and then studies agent patterns for reasoning, acting, and managing context. The lecture concludes with a case study of the minimalist Pi agent harness.

The central message is that design patterns are starting points, not complete solutions. They help structure design decisions, but must be adapted to the application, constraints, and environment.

## Learning objectives

By the end of the lecture, students should be able to:

1. Define common design patterns for workflows and agents.
2. Compare and contrast patterns for agent context management.
3. Explain how reasoning and action patterns shape agent behaviour.
4. Analyse the design decisions embodied in a production agent harness, using Pi as the case study.

---

## 1. Design patterns: purpose and limitations

Design patterns are familiar in software engineering. They describe reusable approaches to building software that is extensible, understandable, maintainable, and easier for others to build upon. The lecture uses the Singleton pattern as an example of a conventional software design pattern.

The same idea applies to agent systems: recurring structures can guide how developers organise reasoning, tool use, orchestration, and context.

However, patterns are deliberately incomplete. The lecture quotes the idea that patterns are “half-baked”: developers must finish them and adapt them to their own environment. A pattern should guide design thinking, not replace creativity or careful engineering.

Agent engineering is still a relatively young and rapidly evolving field. Some approaches, such as ReAct, have remained influential, and MCP is becoming a common way to structure tools. Nevertheless, many design choices continue to evolve.

## 2. Review: models, workflows, and agents

The key distinction is the location of **control flow**.

| System type | Where control flow lives | Typical behaviour |
|---|---|---|
| Model | The application calls the model as one component | Produces an output for the caller |
| Workflow | Program code controls the sequence and orchestration | Executes a defined sequence, including programmed branches and loops |
| Agent | The AI model determines the next action and tool call | Adapts its actions based on observations and decides when to stop |

### 2.1 Predictability and agency

Workflows are generally more predictable because their control flow is explicitly defined in program logic. Agents are more flexible because the LLM chooses what to do next, but this makes their behaviour less predictable and more difficult to evaluate and optimise.

In the lecture's conceptual plot:

- The vertical axis represents **predictability**.
- The horizontal axis represents **agency**, understood as the flexibility of the system and where control flow resides.

### 2.2 Example: IT customer support

Both a workflow and an agent can be used in an IT support setting, but they solve different kinds of problems.

- **Workflow:** classify a support ticket, retrieve the relevant policy, and draft an automatic reply. This is appropriate when the response process is known and repeatable.
- **Agent:** investigate the reported problem, use tools to diagnose it, and take actions to resolve it. This is appropriate when the solution is not known in advance and the system must adapt.

A workflow is a good fit when the task has a clear, repeatable structure. An agent is useful when the system must explore, investigate, and make flexible decisions.

---

## 3. Workflow design patterns

The lecture introduces five patterns from Anthropic's workflow taxonomy:

1. Prompt chaining
2. Routing
3. Parallelization
4. Orchestrator-workers
5. Evaluator-optimizer

Real systems commonly combine several of these patterns.

### 3.1 Prompt chaining

**Definition:** Decompose a problem into a sequence of LLM calls. The output of one call becomes the input to the next. A gate or conditional branch may determine whether the process continues.

**Lecture example – processing an email for a calendar:**

Rather than asking one prompt to extract events, choose emojis, and add the events to a calendar, split the work:

1. Extract the events from the email.
2. Choose an emoji for each event.
3. Pass the result to the calendar operation.

**Trade-off:** Multiple model calls usually increase latency compared with one call. The benefit is that each call has a narrower responsibility, which can improve clarity and accuracy for complicated tasks.

**When useful:** When a complex task benefits from being decomposed into smaller, well-defined stages.

### 3.2 Routing

**Definition:** Process an input and dispatch it to an appropriate downstream model, prompt, or workflow. The routing step behaves somewhat like a switch statement.

Routing can select:

- Different model sizes or capability levels.
- Specialised models.
- Different prompts or downstream workflows.

**Lecture examples:**

- Classify an email as an event-related message or an action item, then send it to the corresponding workflow.
- Estimate the difficulty of a maths problem. Send a simple problem to a small 3B model and a difficult frontier-level problem to a more capable model.

**Benefits:** Routing can handle different input categories appropriately and reduce cost or processing time by reserving expensive models for tasks that need them.

### 3.3 Parallelization

The lecture describes two forms of parallelization.

#### A. Sectioning

Split independent parts of a task and process them concurrently.

**Example – chatbot safety:**

A safety classifier can assess whether a request is safe while another process begins generating a response. If the classifier identifies the request as unsafe, the generated response is not shown.

Another example is evaluating a response against a rubric with ten criteria. Each criterion can be assessed independently and in parallel.

**Benefit:** Each call focuses on one aspect, and parallel execution can avoid the latency of running all independent tasks sequentially.

#### B. Voting

Run the same input through multiple attempts and aggregate the results.

**Example:** Solve a maths problem five times. If three attempts produce the same solution, the system may select that solution.

Voting is useful when multiple independent outputs can provide evidence about which answer is most reliable.

### 3.4 Orchestrator-workers

**Definition:** An orchestrator dynamically decomposes a task into subtasks and delegates them to worker models or agents.

The important distinction from ordinary parallelization is that the orchestrator decides dynamically how many workers are needed and what tasks they should perform.

**Lecture example – building a large application:**

A request to build something as extensive as Photoshop could be divided into subtasks such as:

- Build the user interface.
- Implement the colour picker.
- Develop other independent components.

The orchestrator identifies the work and assigns each part to a worker.

**When useful:** When it is difficult to predict in advance either the number or nature of the subtasks required.

### 3.5 Evaluator-optimizer

**Definition:** One model generates an output; another model or an external verifier evaluates it and provides feedback. The generator then revises the output. This repeats until an acceptance condition is met.

The pattern is most useful when two conditions hold:

1. The desired feedback can be articulated clearly.
2. The evaluator is capable of providing useful feedback.

If the target is a subjective human preference that the model cannot reliably assess, a human-in-the-loop process may be more appropriate.

An external verifier can also provide feedback instead of an LLM evaluator.

### 3.6 Comparing the five workflow patterns

| Pattern | Main idea | Useful when |
|---|---|---|
| Prompt chaining | Sequence multiple calls | A task benefits from decomposition |
| Routing | Choose a downstream path | Inputs belong to different categories or need different model capabilities |
| Parallelization – sectioning | Run independent subtasks concurrently | Several aspects can be processed separately |
| Parallelization – voting | Run multiple attempts and aggregate | Multiple candidate answers can improve reliability |
| Orchestrator-workers | Dynamically create and delegate subtasks | The required subtasks are difficult to anticipate |
| Evaluator-optimizer | Generate, evaluate, and revise | Feedback can be stated clearly and evaluated reliably |

---

## 4. Composing workflow patterns: STORM

The lecture uses **STORM** as an example of a real system composed from several workflow patterns. The system takes a topic from a user and generates a Wikipedia-style article with research, citations, and references.

The example topic is the 2024 Hualien City earthquake.

### 4.1 STORM's outline-generation process

1. **Start with a topic.** The system receives the subject the user wants to understand.
2. **Survey related articles.** It searches for relevant existing material.
3. **Identify perspectives.** It identifies viewpoints that could contribute to a broad account, such as those of seismologists, geologists, politicians, and city residents.
4. **Generate questions from each perspective.** Each perspective asks questions relevant to its interests.
5. **Search for answers.** An expert-style search process finds information and responds to the questions.
6. **Build conversations.** The question-and-answer process continues for a period, creating context for each perspective.
7. **Generate an outline.** The collected conversations inform an article outline.
8. **Create an initial outline in parallel.** A separate branch generates an initial outline directly from the topic.
9. **Write the article.** The system uses the outline and collected references to produce the full article.

### 4.2 Which patterns appear in STORM?

- **Orchestrator-workers:** The system dynamically generates the relevant perspectives. It does not simply hard-code a fixed number of perspectives; the LLM determines how many are useful, subject to a configured maximum.
- **Evaluator-optimizer-like interaction:** The perspective-driven question-and-answer conversations involve generating questions, obtaining answers, and using the answers to guide further questions.
- **Prompt chaining:** The system proceeds through stages such as topic, survey, research, and outline generation.
- **Parallelization:** The perspective-driven research branch runs alongside a branch that directly creates an initial outline. The branches are combined when producing the final outline.

### 4.3 Questions and design considerations raised in class

**Does STORM have internet access?**  
Yes. It searches online for sources.

**Why not generate the outline directly from the topic?**  
The lecture explains that the research and perspective process is intended to increase diversity and broaden coverage. The paper reports that this process produces more diverse and better articles than directly generating an article without the full outline process.

**How should multi-agent systems be benchmarked against one another?**  
The lecturer notes that comparisons depend on the criteria being optimised. For example, one system may cost more but achieve higher accuracy. A comparison should state the relevant dimensions, such as cost and accuracy, rather than treating one system as universally better.

**How long do the perspective conversations continue?**  
The maximum conversation length is controlled by a hyperparameter. The prompt can also instruct the LLM to signal when it has finished asking questions. The system can stop the loop when the maximum length is reached.

**Does a supervisor model evaluate every worker's answer?**  
The lecturer does not believe that STORM uses a separate supervisor LLM to approve or reject each worker's work. The lecturer suggests that a supervisor could be added as another evaluator-optimizer loop, but that is not what the described system does. Such a design would also add cost.

**Can some perspectives receive more attention than others?**  
Yes. The lecturer acknowledges that some conversations may go deeper than others and that the system does not necessarily control for equal depth.

### 4.4 Reported STORM results

The lecture describes comparisons against baselines that generate an article directly, as well as retrieval-augmented generation and an Oracle RAG condition using references selected by a human.

The reported results show:

- Greater similarity to human-written articles for STORM.
- Higher LLM rubric scores for categories including interest, organisation, relevance, and coverage.

The lecture presents these results as evidence for the value of the multi-perspective research workflow.

---

## 5. Automatically searching for workflow architectures: Archon

The lecture next introduces **Archon**, an architecture-search framework for inference-time techniques.

Its goal is to search for an effective workflow architecture given:

- Target benchmarks.
- A budget for inference-time spending.
- A set of available LLMs.
- A collection of inference-time techniques that can be combined.

The framework proposes candidate architectures, evaluates them on the benchmark, and uses the results to guide further search. The lecture identifies Bayesian search as the search method, without going into its algorithmic details.

### 5.1 Building blocks used by Archon

| Component | Function |
|---|---|
| Generator | Takes a query and generates a response |
| Fuser | Combines multiple candidate responses into one response |
| Critic | Identifies strengths and weaknesses in candidate responses |
| Ranker | Orders responses by their estimated likelihood of correctness |
| Verifier | Reasons about an answer and corrects it when it appears incorrect |
| Unit-test generator | Creates criteria that can later be checked by a unit-test evaluator |

The verifier is described as involving two stages: first it reasons about whether the answer is correct, and then it regenerates or corrects the answer based on that assessment.

In the paper's setting, unit-test criteria can include qualities such as conciseness or adequate explanation, rather than only conventional software tests.

### 5.2 How the components are obtained

The lecturer explains that the system uses off-the-shelf LLMs and prompts them to perform the required roles. The components are not necessarily separately trained models.

### 5.3 Example architecture for maths problems

The lecture walks through an architecture discovered for maths problem solving:

1. Generate candidate solutions using several models, including GPT-4o, Llama 3.1, Qwen 2.5, and Wizard.
2. Generate five samples from each model, giving approximately twenty candidate responses.
3. Use Claude to critique the candidates and identify strengths and weaknesses.
4. Use Claude 3.5 Sonnet to rank the candidates.
5. Group candidates and use fusers to combine or select information from each group.
6. Use GPT-4o as a verifier to provide feedback and correct responses.
7. Use a final fuser to produce one output.

The lecturer emphasises that this is an example of an architecture found by search, not a recommendation that every maths system should use exactly this pipeline.

### 5.4 Design considerations and class questions

- **Ranking quality:** LLMs may rank a small set of candidates reasonably well in context, but ranking a very large set, such as 1,000 items, is likely to be much more difficult.
- **Candidate diversity:** Multiple generators are useful only if they produce meaningfully different responses. Without diversity, the value of generating many candidates is reduced.
- **Non-converging reasoning:** The pipeline assumes that each model eventually returns an answer. If it does not, the result may need to be discarded. Prompt design and reasoning/context limits influence whether a model finishes.
- **The fuser's model:** A label such as GPT-4o identifies the model performing the fusion; it does not necessarily mean that the fuser is combining only GPT-4o-generated answers.

### 5.5 Reported result

The lecture reports that, as the token budget is increased and the search is allowed to explore more complicated architectures, Archon discovers architectures that outperform o1 on the maths evaluations described in the paper.

The main point is not that this particular architecture is always best. It is that inference-time workflows can be searched and optimised for a specific setting and budget.

### 5.6 Workflow section recap

- Workflows are generally easier to reproduce and debug than agents.
- The five main patterns are prompt chaining, routing, parallelization, orchestrator-workers, and evaluator-optimizer.
- Practical workflows are often compositions of several patterns.
- Architecture search can help discover combinations of models and inference-time techniques.

---

## 6. Agent design patterns: reasoning and acting

An agent repeatedly calls an LLM, interacts with an environment, receives observations, and continues until it decides to stop.

The key design questions are:

- How should the LLM reason?
- How should it interact with the environment?
- How should actions and observations be represented?

### 6.1 ReAct: reasoning plus acting

**ReAct** combines reasoning with action. It can be understood as a chain-of-thought-style approach for agents: the model reasons about what it should do before making a tool call.

The lecture uses a question about the original purpose of the Apple remote as an example. A direct answer and a reasoning-only answer both fail to identify the correct answer. Search-only tool use also fails to reach it.

With ReAct, the model:

1. Thinks that it needs to search for what the Apple remote was intended to control.
2. Searches for information about the Apple remote.
3. Finds a reference to the Front Row media centre.
4. Recognises that the phrase “Front Row” may refer to something other than the software.
5. Searches again, this time for Front Row software.
6. Finds that it can be controlled by the Apple remote or keyboard function keys.
7. Uses that information to answer the question.

**Key insight:** Reasoning before taking an action helps the agent choose more useful actions and interpret observations.

### 6.2 ReAct prompting and fine-tuning

The original ReAct paper reported an interesting distinction:

- ReAct-style prompting did not always outperform other baselines as model size increased. In one reported setting, relying on the model's parametric knowledge performed better than prompting it to reason, act, and search.
- Fine-tuning a model on ReAct-style reasoning and acting made it substantially better at the task than merely prompting it to follow the pattern.

The lecturer connects this to current practice: post-training models to behave agentically is now common. Modern models may therefore be better prepared for reason-and-act loops than earlier models.

The lecture also shows that including thoughts before actions improved accuracy compared with acting without reasoning.

### 6.3 Reflection and learning from experience

Reflection is a pattern for using prior experience to improve future attempts.

The process contains several components:

1. **Actor LLM:** Attempts the task, takes actions, and interacts with the environment.
2. **Trajectory:** Records the sequence of actions and observations.
3. **Evaluator LLM:** Reviews the trajectory and considers what worked, what failed, and whether the task was completed correctly.
4. **Self-reflection LLM:** Produces a reflection based on the trajectory and evaluation.
5. **Long-term experience memory:** Stores the trajectory and reflection for future use.
6. **Future attempts:** The actor can retrieve these memories when working on later tasks.

The lecture distinguishes two forms of experience:

- The prior trajectory itself.
- The reflection describing what happened and what could be improved.

### 6.4 Reflection example: valid parentheses

The task is to determine whether a sequence of opening and closing parentheses is valid.

An initial solution checks only whether the total number of opening and closing parentheses is equal. Unit tests reveal that this is insufficient because the parentheses may not match in the correct order.

The reflection identifies the mistake: counting alone does not establish that the sequence is valid. On a later attempt, the agent writes code that checks the matching structure, not just the total counts.

The lecture reports that reflection improves agent accuracy over repeated trials. It also highlights that the reflection component contributes more than simply storing previous trajectories.

### 6.5 Limitations of self-reflection

The lecture discusses the paper **“Large Language Models Cannot Self-Correct Reasoning Yet.”**

The described experiments use self-correction prompts that ask the model to review an answer carefully and identify serious problems. On GSM8K and CommonsenseQA, the paper reports that this kind of self-reflection can make capable models perform worse when the baselines are set appropriately.

The lecturer offers several qualifications:

- The reflection approach discussed earlier benefits from external environment feedback, such as running unit tests.
- The cited self-correction findings predate some newer reasoning models.
- Modern reasoning models may already perform self-correction within their reasoning process.
- Adding a separate reflection step should be benchmarked rather than assumed to help.

**Practical lesson:** Reflection sounds useful, but its value must be measured. An additional reflection loop can make performance worse or add unnecessary complexity.

### 6.6 What is the reflection harness?

In the Reflexion-style example, the mechanism is largely prompt-based: the system gives the trajectory to a model and asks it to write a reflection.

The lecturer contrasts this with **CRITIC**, which gives the verifier tools. The verifier can search and interact with external resources, making it more agentic.

The lecture reports that a critic without tools performs worse than a critic with tools in the presented comparison. This illustrates that external verification can be more useful than asking a model to judge its own reasoning without additional evidence.

### 6.7 Choosing what belongs in the model versus the harness

A student asks how developers should decide whether to implement reflection in the harness when the model may already perform it internally.

The lecturer suggests:

- Experiment with different models, including models that are not reasoning models.
- Compare a system with explicit reflection against one without it.
- Establish benchmarks, evaluation procedures, and data first.
- Use controlled ablations to determine which components help.

The lecturer notes that coding agents are effective enough to make it practical to test many design variants and retain the ones that work best.

---

## 7. CodeAct: code as the action format

**CodeAct** argues that code is a useful form factor for taking actions.

The lecture compares two ways to use tools.

### 7.1 Conventional tool calls

A task asks the agent to identify the most cost-effective country in which to buy a particular smartphone model, considering the USA, Japan, Germany, and India.

Available functions include:

- Look up exchange rates.
- Convert currencies.
- Look up taxes.
- Estimate the final price.
- Look up phone prices.
- Estimate shipping costs.

With conventional JSON or text tool calls, the agent repeatedly reasons, calls a tool, receives a result, and then decides what to call next. It may need to repeat this process for each country.

### 7.2 Code as actions

Instead of making every tool call separately, the agent writes a program that calls the available functions.

The generated code can:

1. Loop over all the countries.
2. Look up each phone price.
3. Convert the prices into a common currency.
4. Estimate taxes and shipping.
5. Calculate the final price.
6. Use a minimum operation to select the cheapest option.

The lecture's example returns Japan as the most cost-effective country, at a stated price of US$904.

### 7.3 Reported advantages

The CodeAct paper reports that code-based actions:

- Achieve a higher success rate than JSON or text tool calls in the tested settings.
- Usually require fewer turns.
- Allow loops, calculations, and other programmatic operations to be performed without repeated LLM reasoning between every individual tool call.

The agent can still continue with another round of code generation if the first program does not complete the task.

### 7.4 Tool exposure and progressive disclosure

A student asks how to avoid exposing too many tools to the model.

The lecturer introduces **progressive disclosure**: make tool or capability information available only when it is needed. This reduces unnecessary tool information in the model's context and is revisited in the context-management section.

---

## 8. Planning before execution

The next pattern is **planning then executing**.

The central idea is that an agent can first create a plan and then turn that plan into a workflow. Once the plan has been created, execution may no longer require the LLM to reason after every tool result.

### 8.1 ReWOO: Reasoning Without Observation

The lecture introduces **ReWOO (Reasoning Without Observation)** using a multi-step question-answering task: identify the cognac house that makes the main ingredient of a named drink.

The agent first generates a plan:

1. Search for information about the drink.
2. Retrieve its Wikipedia article.
3. Determine the drink's main ingredient from the article.
4. Search for information about that ingredient.
5. Identify the cognac house associated with it.
6. Use the collected results to produce the answer.

The important feature is that the agent creates the sequence and specifies how the output of one tool call will become the input to a later step **before** executing the tools.

A worker then runs the plan:

- Retrieve the first page.
- Pass its contents into the next planned step.
- Retrieve the next result.
- Pass that result into the following step.

The tool calls can be chained as a workflow without requiring an LLM reasoning step between every observation.

### 8.2 ReAct compared with ReWOO

| ReAct | ReWOO |
|---|---|
| Reason, call a tool, observe the result, and reason again | Generate the plan and dependencies first, then execute the planned steps |
| The LLM is repeatedly involved in choosing the next action | Execution can proceed as a preconstructed workflow |
| Tool results are appended to context between reasoning steps | Outputs are connected to later inputs according to the plan |

The lecture reports that ReWOO uses fewer tokens and achieves higher accuracy than the ReAct baseline in the comparison shown.

### 8.3 LLM Compiler

The lecture also introduces **LLM Compiler**.

Example question: How much would Microsoft's market capitalisation need to increase to exceed Apple's?

The system plans a directed acyclic graph (DAG):

1. Search for Microsoft's market capitalisation.
2. Search for Apple's market capitalisation.
3. Perform the calculation using the two outputs.
4. Use an LLM to formulate the final response.

Independent searches can run in parallel. If execution fails, the system can dynamically replan.

### 8.4 Relationship to code generation

The lecturer connects planning and execution to CodeAct. A generated program can express the actions, dependencies, and data flow directly. This can provide more flexibility than generating a separate workflow graph.

The lecturer notes that code generation has, in many ways, superseded some explicit dynamic-workflow approaches, while planning remains important for orchestration and sub-agent workflows.

### 8.5 Agent reasoning-and-acting recap

The lecture summarises the patterns as follows:

- **ReAct:** Reason before acting.
- **Reflexion:** Use experience and feedback to improve future attempts, while measuring whether reflection actually helps.
- **CodeAct:** Code is a useful format for expressing actions.
- **ReWOO / LLM Compiler:** Plan actions and dependencies in advance, then execute them as a workflow or DAG.

Modern agents use ideas such as code generation and parallel tool calling to implement some of these approaches. Workflows may also be generated for sub-agents.

---

## 9. Context management

An agent's LLM call must be constructed from some combination of instructions, conversation history, tool information, observations, documents, and other knowledge. **Context management** is the process of deciding what enters the model's context and how it is organised.

### 9.1 Prompt engineering versus context engineering

- **Prompt engineering** focuses on writing instructions that encourage the model to behave and respond in a desired way.
- **Context engineering** focuses on selecting and organising the large amount of potentially relevant information available to the model.

An agent may have access to documents, tools, instructions, and domain knowledge. These cannot necessarily all be included in every context window. The system must select what is useful for the current task.

The lecture revisits the long-context problem: when a relevant fact is buried in the middle of a very long context, models may have difficulty using it. Even capable models can benefit from carefully engineered context.

### 9.2 Two principles of context engineering

#### Keep context focused

Include only the information needed for the current task. Keeping the entire conversation history and every observation can create unnecessary context bloat and degrade performance.

#### Preserve continuity

When context is changed or reduced, preserve:

- Requirements.
- Goals.
- Constraints.
- Progress.
- Important decisions and information needed for the next steps.

Removing important constraints can cause the agent to behave in ways that were not intended.

The lecturer also notes the practical importance of preserving the KV cache. Reordering or changing earlier context can invalidate cached key-value states and increase inference time.

### 9.3 Context-management patterns covered

The lecture introduces five patterns:

1. Persistent event log.
2. Memory offloading.
3. Compaction.
4. Observation masking.
5. Context isolation.

### 9.4 Persistent event log

The lecture uses **OpenHands** as the example.

An event log records the interaction between the user and the agent, including:

- User messages.
- Agent responses.
- Actions and tool calls.
- Tool outputs and other observations.

Each event is a tagged object containing information such as its source, content, and how it should be rendered for the agent.

**Example request:** Create a list of numbers from 1 to 10 and build a webpage to display them on port 5,000.

As the agent works, its actions and observations are appended to the event stream.

When the LLM needs to act again, the system reconstructs its input from the event log:

1. Start with the complete event list.
2. Filter for events that can be converted into LLM input.
3. Group actions as appropriate.
4. Convert the events into messages.
5. Send the reconstructed messages to the LLM.

**Important distinction:** The event log preserves what happened. The representation sent to the LLM can change without deleting the underlying record.

This means that even if the system later removes or compresses parts of the trajectory in the model's context, the original events remain available in the log.

An event log can also support external monitoring and hooks. For example, an observer can react to an LLM response and dispatch another operation.

### 9.5 Memory offloading

Memory offloading stores information outside the active context window so it can be retrieved later.

The lecture briefly introduces **MemGPT**, which is discussed in more depth in a later lecture.

The example describes a conversation in which a person mentions that their boyfriend, James, baked them a birthday cake. The agent can store facts such as:

- The person's birthday is February 7, based on the conversation date.
- Their boyfriend is named James.

When the person talks to the agent later, it can retrieve relevant information from its memory rather than keeping every personal fact in the active context at all times.

Memory can be implemented in several ways, including RAG and tool calls that search and retrieve stored information.

### 9.6 Compaction

Compaction reduces a long interaction history into a shorter representation.

In an agent loop, the context may contain:

- System instructions.
- User instructions.
- Model reasoning.
- Actions.
- Observations.

As the loop grows, the context may become too long.

**Basic compaction approach:**

1. Set a context limit below the model's full available capacity.
2. When the limit is reached, ask the model to summarise the earlier interaction.
3. Continue using the summary and the remaining recent context.

A more sophisticated approach can make compaction agentic: the model may use tools to search for relevant information while deciding what to retain.

**Trade-off:** More sophisticated compaction may preserve useful information more effectively, but it can add latency because the system must perform another model-driven process.

### 9.7 Observation masking

The lecture contrasts compaction with **observation masking**, discussed in a paper referred to as *The Complexity Trap*.

The motivation is that observations can consume much more context than the agent's reasoning and actions. For example:

- A web search may return a large document.
- A program may produce a large result file.
- The agent may receive extensive output that is no longer needed in full.

Instead of asking an LLM to summarise the entire history, the system can truncate or remove older observations from the context.

The assumption is that the agent has already used the relevant information from those observations. The full observations remain preserved in the event log.

A programmatic rule might remove older observations after a fixed number of turns. The system must consider KV-cache invalidation when it changes the context. It may therefore choose to perform masking only every several turns and then prefill the updated context again.

Observation masking may be combined with compaction if masking alone does not keep the context below the limit.

**Reported comparison:** The lecture describes a comparison of solve rate against agent cost. LLM summarisation (compaction) and observation masking show broadly similar performance in the presented results, with observation masking sometimes slightly better. Observation masking can be simpler and avoid the extra model call and latency required to generate a summary.

### 9.8 Context isolation

Context isolation prevents one task from filling the main agent's context with information that is only needed for a subtask.

The lecture describes two approaches.

#### A. Sub-agents

A main agent can delegate a document-heavy or research-heavy task to a sub-agent.

- The sub-agent receives its own context window.
- It performs the detailed search and reasoning.
- It returns a short summary to the main agent.

This keeps the main agent's context focused on orchestration and the overall task.

#### B. Progressive disclosure

Progressive disclosure makes capabilities or instructions available only when needed.

The lecture uses **skill files** as an example. A PDF-processing skill file might contain:

- Instructions for processing PDFs.
- Relevant procedures.
- Code examples.

The system can make the skill available to the model without including the full contents of every skill in the initial context. When the agent needs to process a PDF, it requests or loads the relevant skill, adding its instructions to the working context.

### 9.9 Skills versus tools

A student asks how skills differ from tools.

- **Tools** perform actions in the environment. The agent calls a tool to do something.
- **Skills** provide instructions and knowledge to the agent by adding information to its context. The agent still needs to call tools to perform the actual actions.

The system may list the names or locations of available skills in the context, but it does not need to include the complete contents of every skill file from the beginning.

The lecturer confirms that the skill information can be included in the system prompt so that it survives compaction.

### 9.10 Combining context-management patterns

These strategies are compatible and can be combined. For example:

- Offload knowledge to memory, then compact the active context.
- Preserve a complete event log while truncating older observations in the LLM input.
- Use sub-agents to isolate large research tasks.
- Use progressive disclosure to load skills only when required.

The lecture also presents a context-management taxonomy attributed to a LangChain blog post:

| Category | Meaning | Patterns discussed |
|---|---|---|
| Write context | Store information for later use | Event records and memory |
| Select context | Retrieve relevant information | Retrieval and memory access |
| Compress context | Reduce the amount of active context | Compaction and observation masking |
| Isolate context | Keep separate tasks in separate contexts | Sub-agents and progressive disclosure |

The practical principles remain: keep context focused and preserve continuity.

---

## 10. Case study: Pi, a minimalist agent harness

The final part of the lecture analyses **Pi**, a minimalist agent harness.

Its design philosophy is that developers should adapt Pi to their workflows, rather than adapting their workflows to Pi. Pi is intentionally small and extensible, allowing users and the community to add the capabilities they need.

### 10.1 What Pi does not include

The lecturer lists several features that Pi does not provide by default:

- No sub-agents.
- No permission checks.
- No plan mode.
- No built-in to-do lists.
- No background Bash execution.
- Operations execute within the working session.

### 10.2 Built-in tools

The lecture lists the following tools:

- `read`
- `write`
- `bash`
- `PowerShell`
- `edit`
- `grep`
- `find`
- `ls`

Only four are enabled by default:

- `read`
- `bash`
- `edit`
- `write`

The tool set is deliberately minimal. Many other operations can be performed by writing code and executing it through Bash.

### 10.3 Agent loop

Pi uses a **ReAct-style loop**:

1. The model reasons.
2. It issues a JSON-formatted tool call.
3. The tool executes.
4. The result becomes an observation.
5. The model reasons again.

Although the tool interface uses JSON calls, a Bash call can contain a complete script. This means that Pi can also support a CodeAct-like style of action: the model can write a program that performs several operations in one tool call.

### 10.4 Context representation

Pi represents context as a tree. The user can return to a previous branch and continue from that point.

This resembles an event-log approach:

- Events are stored in the context structure.
- The system converts the stored information into LLM input.
- A previous point can be selected as the basis for a new branch.

Pi also supports progressive disclosure through skill files.

### 10.5 Compaction in Pi

Pi uses a standard compaction approach with a cutoff point.

The system identifies the first entry that should be retained verbatim:

- Entries before the cutoff are provided to an LLM for summarisation.
- Entries after the cutoff are retained verbatim.

The next model input then consists of:

1. The system prompt.
2. The summary of the earlier conversation.
3. The uncompressed, recent conversation turns.

### 10.6 Safety model

The lecturer highlights a significant limitation: Pi does not include built-in permission prompts for dangerous commands or a manual/automatic approval mode.

It runs with the same permissions as the process that launched it. It does not display permission pop-ups, so it can effectively be treated as operating in automatic mode.

This can be risky depending on the application and the permissions available to the process.

### 10.7 Pi recap

| Aspect | Pi's design |
|---|---|
| Philosophy | Minimal harness that developers extend for their own workflows |
| Default tools | Bash, Read, Write, Edit |
| Agent loop | ReAct-style reasoning and JSON tool calls |
| Code execution | Bash can execute larger generated scripts |
| Context structure | Tree with the ability to return to earlier branches |
| Event handling | Event information is converted into LLM input |
| Progressive disclosure | Skill files |
| Compaction | Summarise entries before a cutoff; retain later turns verbatim |
| Built-in safeguards | No permission checks or confirmation pop-ups by default |

### 10.8 Questions about Pi

**Why can a minimalist harness work so well without many built-in features?**  
The lecturer suggests that underlying models have become sufficiently capable that elaborate harness features are not always necessary. A simple core, extended only where needed, can be an effective design approach.

The lecturer nevertheless identifies safety as a weakness of Pi, depending on the application.

**Could a weaker open-source model be paired with a more sophisticated harness to save money?**  
Yes. The lecturer describes this as a trade-off worth testing: stronger models may work well with simpler harnesses, while weaker models may need more support from the harness. The right combination should be evaluated for the target task.

---

## 11. Overall chapter summary

This lecture moves from fixed workflow structures to more flexible agent behaviour, then examines how the agent's context should be managed.

### Workflow patterns

- **Prompt chaining:** Split a task into sequential model calls.
- **Routing:** Send inputs to the appropriate model or workflow.
- **Parallelization:** Run independent tasks or repeated attempts concurrently.
- **Orchestrator-workers:** Dynamically decompose and delegate work.
- **Evaluator-optimizer:** Generate, assess, and revise outputs.

### Agent reasoning and action patterns

- **ReAct:** Reason before taking an action.
- **Reflection:** Learn from prior trajectories and feedback, but verify that reflection improves performance.
- **CodeAct:** Express actions as executable code.
- **Planning then execution:** Generate a plan or DAG before running tool calls.

### Context-management patterns

- **Persistent event log:** Preserve the complete record while reconstructing the LLM input as needed.
- **Memory offloading:** Store information outside the active context and retrieve it later.
- **Compaction:** Summarise older context.
- **Observation masking:** Truncate or remove older observations from the active context.
- **Context isolation:** Use sub-agents and progressive disclosure to keep the main context focused.

### Pi case study

Pi demonstrates that an agent harness can be intentionally minimal. It uses a ReAct-style loop, a small default tool set, event-based context handling, skill files, and compaction. Its lack of built-in permission safeguards is an important limitation.

### Key engineering lessons

1. Patterns are reusable starting points, not universal recipes.
2. Choose workflows when the control flow is known and repeatable; use agents when the next action must adapt to observations.
3. Real systems combine multiple patterns.
4. Additional model calls can improve decomposition or evaluation, but they add latency and cost.
5. Reflection and other seemingly beneficial techniques must be evaluated rather than assumed to help.
6. Code can express loops, calculations, and multi-step actions more efficiently than repeated individual tool calls.
7. Context engineering is essential: keep the context focused while preserving requirements, goals, constraints, and progress.
8. Preserve the complete interaction record where possible, even if the LLM sees only a compressed or filtered representation.
9. Progressive disclosure reduces unnecessary instructions and capability descriptions in the active context.
10. The appropriate balance between model capability and harness complexity depends on the task and should be tested.

---

## 12. Terminology reference

| Term | Meaning in this lecture |
|---|---|
| Agent | A system in which the LLM determines actions and the next steps based on observations |
| Workflow | A system whose control flow is defined by program code |
| Control flow | The logic determining which operation happens next |
| Prompt chaining | Decomposing a task into sequential LLM calls |
| Routing | Dispatching an input to an appropriate model, prompt, or workflow |
| Parallelization | Executing independent work or repeated attempts concurrently |
| Sectioning | Splitting a task into independent aspects for parallel processing |
| Voting | Aggregating multiple attempts at the same task |
| Orchestrator-workers | Dynamically assigning generated subtasks to workers |
| Evaluator-optimizer | A generate–evaluate–revise loop |
| STORM | A system that researches multiple perspectives to generate a Wikipedia-style article |
| Archon | A framework that searches for effective inference-time architectures |
| Generator | A component that produces a candidate response |
| Fuser | A component that combines candidate responses |
| Critic | A component that identifies strengths and weaknesses |
| Ranker | A component that orders candidate responses |
| Verifier | A component that checks and may correct a response |
| ReAct | A reasoning-and-acting pattern for agents |
| Reflection | Reviewing prior experience to guide future attempts |
| Trajectory | The sequence of actions and observations during an attempt |
| Episodic memory | Stored information about previous experiences or attempts |
| CRITIC | An approach that gives the verifier tools for external checking |
| CodeAct | Using generated code as the format for agent actions |
| ReWOO | Reasoning Without Observation; planning tool dependencies before execution |
| DAG | Directed acyclic graph; a dependency graph with no directed cycles |
| Context engineering | Selecting and organising information for the model's context |
| KV cache | Cached key-value states used during transformer inference |
| Persistent event log | A record of user messages, agent actions, and observations |
| Memory offloading | Storing information outside the active context for later retrieval |
| Compaction | Summarising older context to reduce its size |
| Observation masking | Truncating or removing older observations from the active context |
| Context isolation | Separating work into distinct context windows |
| Progressive disclosure | Loading instructions or capabilities only when needed |
| Skill file | A file containing instructions or knowledge that can be added to the agent's context |
| Agent harness | The surrounding software that manages the agent loop, tools, and context |
| Pi | A minimalist, extensible agent harness |

---

## Translation and source note

This chapter is an English translation and structured rendering of the supplied lecture transcript. The source is an English speech-to-text transcript with occasional transcription artefacts and unclear phrases; obvious wording issues have been lightly normalised where the intended meaning was clear. The lecture's sequence, examples, explanations, and student questions have been preserved as far as the transcript supports them.

Technical claims, paper results, model comparisons, and numerical examples are presented as described by the lecturer. They have not been independently fact-checked or updated with outside sources.
