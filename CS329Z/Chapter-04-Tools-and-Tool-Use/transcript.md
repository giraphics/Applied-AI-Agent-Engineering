# CS329Z – AI Agent Engineering
# Chapter 4: Tools and Tool Use in AI Agents

> **Translation note:** This chapter is an organised English translation of the supplied Arabic speech-to-text transcript. It preserves the lecture’s sequence, examples, terminology, questions, and explanations. Obvious speech-recognition repetitions and transcription artefacts have been lightly cleaned up where the intended meaning is clear. Some names and technical terms have been normalised to their commonly used spellings (for example, Toolformer, ToolBench, Gorilla, MCP, and AST). Numerical claims and research summaries are reported as presented in the lecture; they have not been independently fact-checked.

---

## 1. Lecture Overview

This lecture focuses on **tools** and why they are essential to AI agents.

The lecture is organised around several questions:

1. Why do AI agents need tools?
2. What is a tool in the context of a large language model (LLM)?
3. How can a model learn which tool to use, when to use it, and what arguments to provide?
4. How can tool use scale from a handful of tools to thousands of APIs?
5. How can tools be exposed through standard interfaces?
6. How can tool use be evaluated, including multi-step tool use?

The lecture first revisits important limitations of Retrieval-Augmented Generation (RAG), then introduces tools and early approaches to learning tool use. It proceeds to large-scale tool-use systems, standard interfaces such as REST, function calling, and the Model Context Protocol (MCP), and finally datasets and evaluation methods.

---

## 2. Brief Review: RAG and Its Limitations

RAG is a design principle in which a system retrieves external information while answering a question or carrying out a task. The model then uses the retrieved content to improve its response.

A typical RAG process can be described as:

1. Retrieve relevant information.
2. Read or process the retrieved information.
3. Generate an answer using that information.

RAG is useful, but it has several failure modes.

### 2.1 Retrieval-side problems

The retrieval system may return information that the model should not be allowed to access. The lecture refers to this as **permission leakage**.

A system must therefore consider not only whether a document is relevant, but also whether the user or agent is authorised to retrieve and use it.

### 2.2 Reader-side problems

Even when the correct information is retrieved, the model may fail to use it effectively.

One important issue is **“Lost in the Middle.”** Models often make better use of information located near the beginning or end of a long context than information placed in the middle.

Other reader-side problems include:

- **Distraction:** The agent may be distracted by content that is similar to the query but not actually relevant.
- **Conflicting evidence:** The retrieved sources may disagree. For example, a question about whether drinking milk is healthy may return articles describing benefits as well as articles describing disadvantages. The agent must decide how to handle conflicting evidence.

### 2.3 Errors that compound across the pipeline

RAG is a compound system. It involves retrieval, reading, and generation. An early error can create later errors:

- An incorrect retrieval result can mislead the reader.
- A reader that overlooks relevant evidence can produce an incomplete answer.
- The generation stage can misrepresent or invent evidence even when the correct source was retrieved.

### 2.4 Prompt injection

A further risk is **prompt injection**. A malicious actor may place harmful or manipulative instructions inside documents that are later retrieved. If the agent treats those instructions as trusted instructions, the retrieved content can compromise the RAG system.

The lecture notes that prompt injection will be examined in more detail later in the course.

---

## 3. The “Lost in the Middle” Phenomenon

### 3.1 Basic experimental setup

Consider a question-answering prompt that instructs a model to produce a high-quality answer using only the supplied search results.

The system is given several documents. One of them contains the correct answer. The model is expected to read the documents, identify the relevant one, and answer the question.

This raises several questions:

- What happens if the model receives many more than three documents?
- What happens if the correct document appears at position 13 or 43 rather than position 2?
- Does the position of the relevant document affect the answer?

The lecture describes the answer as yes.

### 3.2 Position bias and the U-shaped performance curve

The reported results show a characteristic **U-shaped curve**:

- Models tend to use relevant information well when it appears near the beginning of the context.
- They also tend to use it well when it appears near the end.
- Performance becomes worse when the relevant information is located in the middle.

This is called the **Lost in the Middle** effect and is also described as position bias.

The lecture gives an example of GPT-3 Turbo:

- Answering from the model’s parametric knowledge alone was reported at a score of 56.
- Providing the relevant document raised the score to 88.
- However, when the relevant document appeared in the middle of the sequence, performance could fall below the result obtained without retrieval.

The important point is that the correct answer can be present in the context and still be ignored by the model.

### 3.3 More retrieved documents do not necessarily improve performance

The lecture then considers how performance changes as the number of retrieved documents increases.

The yellow line in the cited experiment represents how often the answer is present in the retrieved set. It rises gradually and reaches approximately 90% when around 50 documents are retrieved.

The other lines represent reader performance. Many readers appear to saturate after roughly 10–20 documents, at approximately 50–60% in the illustrated results; some perform worse.

The gap between the retrieval curve and the reader-performance curves suggests that the model cannot make effective use of all the information that has been retrieved.

Therefore:

- Retrieving more documents does not automatically produce better answers.
- The number of documents, **K**, must be selected carefully.
- Re-ranking can help prioritise the most useful documents.
- The system must account for the model’s ability to process and use the retrieved context, not just the retriever’s ability to find relevant material.

### 3.4 The “Needle in a Haystack” evaluation

The lecture also discusses the **Needle in a Haystack** test.

The experiment places one relevant fact inside a much longer context and varies:

- The total context length.
- The position of the relevant fact.
- The model’s ability to answer a question about that fact.

The lecture describes results for Claude 2.1 with contexts extending to around 200,000 tokens. Shorter contexts appear mostly successful. As the context grows, more failures appear, especially when the fact is located away from the most recently read portion of the context.

The lecture then describes a similar test for GPT-4 with a context window of approximately 128,000 tokens. The overall results are better, but there is still some degradation in particular regions of the context, including a region around 73,000 tokens in the illustrated results.

The central lesson is that **a large context window does not guarantee reliable use of all information inside that window**. A model may technically accept a very long context while still failing to retrieve a fact from it reliably.

### 3.5 Why might information in the middle be missed?

In response to a student question, the lecturer offers several possible explanations:

1. **Attention and long-range dependencies:** Information located in the middle of a long sequence may be harder for the model to use when it must connect it to information elsewhere.
2. **Position bias:** The model may exhibit a preference for information at particular positions.
3. **An analogy with human memory:** When people receive a great deal of information, they may focus on what happened recently and forget details from earlier in the week.

The lecturer presents these as possible intuitions rather than a complete explanation.

### 3.6 RAG remains useful

A student asks whether there is an alternative to RAG when external knowledge is needed.

The lecturer’s response is that the limitations do not mean RAG is a bad approach. Retrieval is still a powerful way to provide models with external information that they did not memorise during training. Retrieval itself can also be considered a form of tool use.

The recommendation is to continue using RAG when external data is required, while adding checks such as:

- Verifying that retrieved information is safe and authorised.
- Checking that the model is not overlooking important evidence because of position bias.
- Validating generated claims against their sources.
- Checking that retrieved content has not been manipulated by malicious actors.

---

## 4. Citation Hallucinations and Evidence Reliability

RAG was initially attractive partly because LLMs hallucinate and users wanted evidence and references to support generated answers.

For example, if a model claims that coffee is harmful to health, a user may ask it to provide the article supporting that statement. This is a form of citation or evidence attribution.

However, citations can themselves be hallucinated because they are also generated by language models.

A model may provide a reference that looks convincing but is incorrect or does not support the claim. The lecture refers to the well-known legal case in which a lawyer used LLM-generated legal material containing fabricated cases.

### 4.1 Citation precision and recall

The lecture discusses tables from the research on “Lost in the Middle,” comparing search and answer services such as Bing, Perplexity, and You.com.

The lecturer notes that users rated the usefulness of the answers highly, around 4.5 on a five-point scale. However, citation quality was less impressive.

The lecture reports citation precision of approximately 75. In the lecturer’s interpretation, this means that about one quarter of the citations could be false or hallucinated. Citation recall was also described as low.

The broader lesson is that a fluent, useful-looking answer does not guarantee that its citations are correct or complete.

### 4.2 Research and academic integrity

The lecture connects citation hallucination to academic research.

It describes a study of NeurIPS proceedings that reportedly identified at least 100 newly hallucinated citations. The lecturer also mentions encountering many hallucinated references in ICLR submissions and says that the conference took action against papers containing hallucinated references.

The lecturer extends the warning to student research and course projects:

- Do not assume a reference is genuine simply because it looks plausible.
- Verify that every cited paper, author, venue, and link exists.
- Check that the cited source actually supports the statement being made.
- Ensure submitted work reflects the student’s own standards and the required quality.

---

## 5. Why LLMs Need Tools

The lecture moves from RAG limitations to the broader reasons why LLMs need tools.

### 5.1 Models can be capable yet unreliable at particular tasks

The lecturer revisits examples from the GPT-4 period.

A model might be unable to answer simple questions about current information, such as:

- Who is the current President of the United States?
- What day of the week is today?

At the same time, it may solve difficult mathematical or reasoning problems.

The lecture gives a multiplication example: asking GPT-4 to calculate 999 × 867. The model produces an answer, but the answer shown in the lecture is incorrect. The lecturer reports accuracy of around 59% for the multiplication setting being discussed.

A further example uses the more reasoning-oriented O1 model. As the number of digits in multiplication problems increases, the illustrated results show more failures.

The lecturer generalises this pattern beyond multiplication. Similar degradation can occur in:

- Multi-step logical reasoning.
- More complex puzzles.
- Dynamic programming.
- Tasks that require a longer sequence of dependent decisions.

The point is not that models cannot do these tasks at all. Rather, their reliability can decrease as the task becomes more complex or requires more steps.

### 5.2 Limitations involving external and current information

Models also struggle with information that is:

- New or outside their training data.
- Rare or part of the long tail of events.
- Private or internal to an organisation.
- Live or time-sensitive.

For example, a model cannot reliably report current weather in a particular place if it has no access to current weather information.

### 5.3 Models are language-oriented, but the world is not

LLMs are naturally good at processing text, code, and mathematical representations. But many useful systems expose information through non-linguistic interfaces, including:

- APIs.
- Databases.
- Live services.
- Physical devices and robots.
- Browsers and other interactive environments.

An agent may need to interact with these systems rather than merely describe them.

### 5.4 Tools provide specialised capabilities

Instead of asking the model to perform every operation internally, we can delegate suitable work to specialised tools.

Examples include:

| Model limitation or need | Possible tool |
|---|---|
| Unreliable arithmetic | Calculator |
| Difficulty implementing a complex algorithm directly | Code execution |
| Symbolic or exact mathematical work | Symbolic solver |
| Knowledge outside training data | Retrieval or RAG |
| Current events and live information | Web search or news API |
| Current weather | Weather API |
| Private organisational information | Internal search or company database |
| Non-linguistic services | Function calls and APIs |
| Web interaction | Browser |
| Physical-world interaction | Robotics interfaces |
| Image creation | Image-generation system |

Tools allow agents to do more than an LLM can reliably do on its own. The ability to use tools is therefore an important characteristic of agentic systems.

---

## 6. What Is a Tool?

In this lecture, a tool is not simply a physical object such as a car. The focus is on tools used by LLM-based systems.

A tool can be understood as:

> A function interface to a computer program that runs outside the language model. The model generates a tool call and supplies the arguments needed to use that program.

Two aspects of this definition are important.

### 6.1 Tools are external

The model does not necessarily perform the operation itself. It generates the arguments, while an external program executes the task.

For example:

- The model asks a time service for the current time.
- The service returns the time.
- The model uses the result in its response.

Similarly, the model can send a multiplication operation to a calculator and use the returned answer.

### 6.2 Tools are represented through function-like interfaces

A tool is often represented as a structured textual interface containing:

- A name.
- A description or signature.
- Parameters or arguments.
- A result returned by the external system.

This representation is useful because LLMs are trained to process text. If tool use can be expressed in a structured textual format, the model can learn to generate the appropriate calls.

### 6.3 Examples of tool categories

The lecture gives a broad range of examples:

1. **Knowledge access:** Search engines, question-answering systems, retrieval systems, and internal knowledge bases.
2. **Computation:** Calculators and other computational services.
3. **Real-world information and actions:** Weather, location, calendars, and email.
4. **Non-text media:** Image-generation tools.
5. **Existing specialist systems:** Machine-translation models, dictionaries, and other models or systems previously developed for specialised tasks.

The definition of a tool is therefore broad. An existing model or service can itself be exposed as a tool.

### 6.4 Example: calculator and weather tools

For a multiplication task such as 17,423 × 3,892, the LLM may generate a specific tool-call marker and the arguments for a calculator. The calculator performs the operation and returns the result.

For a weather question, the model may call a weather-checking tool. The tool queries an external service or database and returns current conditions, which the model can then explain to the user.

In both cases, the tool call is represented as structured text or arguments, while the actual work is performed externally.

---

## 7. Tool-Calling Challenges

A student raises a question about the evolution from traditional interface-definition systems and distributed objects, where type checking was used to ensure that interface calls were valid, to LLM-generated strings and semantic correctness.

The lecturer acknowledges that this is a real problem.

Because the model generates the function name and arguments, it may invent:

- A function that does not exist.
- An invalid parameter.
- A parameter value with the wrong type.
- A malformed argument string.
- A plausible-looking but semantically incorrect call.

External validation can reject these calls, but validation does not eliminate the model’s tendency to hallucinate.

Another student asks whether a model can write Python code or create a helper function during a task.

The lecturer says that this is possible. A model may recognise that a task would be easier if it created a new interface or helper tool while working. Research has explored this type of dynamically created tool.

However, this introduces further risks:

- The generated tool may itself be incorrect.
- The model may hallucinate an API or implementation.
- The model may reproduce an interface it has seen before without checking whether it exists or is suitable.

---

## 8. Learning to Use Tools: Toolformer

The lecture next examines how a model can learn when and how to use tools.

The central questions are:

- When should the model call a tool?
- Which tool should it choose?
- What arguments should it provide?
- How should it incorporate the returned result into its generated text?

The lecture introduces **Toolformer**, an early Meta research system designed to teach language models to decide which API to call, when to call it, what arguments to generate, and how to use the returned result.

### 8.1 Toolformer’s tool set

The original Toolformer setup used five tools:

1. A question-answering system.
2. A calculator.
3. A search engine.
4. A translation system.
5. A calendar.

This was a small tool set compared with modern agent systems, which may have access to thousands of tools.

### 8.2 Tool calls inserted into text

Toolformer represents tool use inside a text sequence.

For example, consider a sentence that says:

> Of 1,400 participants, 400 passed the test.

To generate the percentage correctly, the model needs to calculate 400 divided by 1,400. A calculator call can be inserted into the sequence so that the model receives the value and continues generating.

Another example is a sentence beginning:

> The New England Journal of Medicine is a registered trademark of …

At that point, the model may benefit from using a question-answering tool to ask who the publisher is. The tool returns the relevant organisation, and the model continues the sentence.

These examples illustrate several decisions that the model must learn:

- Why call a tool at this point?
- Why use question answering rather than translation?
- Why use a calculator rather than continue from the model’s own knowledge?

### 8.3 Toolformer’s four-stage process

The lecture describes the process in four broad stages.

#### Stage 1: Identify candidate insertion positions

Given a sentence, the system identifies positions where inserting an API call may be useful.

The lecture denotes a candidate position by \(i\). The position is selected based on the probability that inserting a tool call there will improve the model’s continuation.

In other words, the system first asks: **Where in the text would a tool call make sense?**

#### Stage 2: Sample candidate API calls

Once a candidate position is selected, the system samples possible tool calls.

At a particular position, it might consider:

- A question-answering call.
- A mathematical calculation.
- A search call.
- Another available API.

The system generates candidate calls and executes them. Execution takes place outside the language model.

#### Stage 3: Execute the candidate calls

Each candidate API call is run, and the system receives the corresponding output.

For example, a question-answering call may return “City of Steel” for the prompt “Pittsburgh is known as the …”

This produces a candidate sequence containing the original text, the tool call, and its result.

#### Stage 4: Filter calls by their effect on the model’s loss

The system must decide which candidate calls are genuinely useful.

Toolformer uses a loss-based comparison. The lecture describes a weighted cross-entropy loss over the tokens generated from the insertion position onward.

A distance-dependent weight \(w\) is applied so that tokens immediately following the tool call have greater influence than tokens much farther away.

The system compares:

- A sequence with the tool call and its execution result.
- A baseline with no API call.
- A baseline with the API call but without its returned result.

The completed tool call is retained when it improves the loss sufficiently relative to the baselines.

### 8.4 Worked example: Pittsburgh

Suppose the text prefix is:

> Pittsburgh is known as the …

The question-answering tool returns:

> City of Steel.

The lecture gives illustrative loss values:

| Configuration | Loss |
|---|---:|
| No API call; continue from the prefix | 2.5 |
| API call without providing its result | 2.1 |
| API call with the execution result | 0.8 |

Lower loss is better.

The improvement associated with the completed tool call is therefore 1.3 relative to the no-call baseline. The system considers the call useful and retains it.

The process can be repeated for other candidate calls. The call that provides the best improvement is selected.

### 8.5 Execution failures and reliability

A student asks whether the method is reliable if the external server caches answers or behaves in ways the training process cannot control.

The lecturer agrees that execution depends on external systems. Possible problems include:

- The question-answering server is unavailable.
- The call is malformed.
- The server returns an error.
- The returned value is incorrect.
- The service behaves differently from what the model expects.

These execution failures become part of the cost and limitations of the approach. The lecturer notes that the learning-based method is not necessarily the final or best solution.

### 8.6 Reported Toolformer results

The lecture describes Toolformer evaluations across five task categories:

- Fact checking.
- Question answering.
- Mathematics.
- Time-related questions.
- Multilingual tasks.

The model used in the example is GPT-J, which is smaller than GPT-3. The lecturer reports that Toolformer improves performance in mathematics, temporal information, fact completion, and multilingual tasks. In some comparisons, the smaller model with tool use performs better than a much larger model without the same tool-use capability.

The main lesson is that learning to use tools can significantly increase a model’s effective capability.

### 8.7 Token-level tool invocation versus agent-level decisions

A student asks whether the model decides to use a tool while generating its token stream, or whether an agent makes the decision after one generation cycle and then performs another cycle.

The lecturer distinguishes two styles:

- In the early token-level approach, a particular generated token or marker triggers a tool call. The result is inserted into the sequence, and generation continues.
- In more recent agentic systems, the agent may decide at a higher level that a tool is needed for the current task. It can retrieve or select one tool, inspect the result, try another tool if necessary, and maintain a record of its tool-use steps.

The latter is closer to the iterative tool-use loop commonly associated with modern agents.

---

## 9. Tools as Tokens: ToolkenGPT

The lecture introduces another research direction that treats tools as if they were tokens in the model’s vocabulary. The transcript refers to this approach as **ToolkenGPT**.

The basic idea is to give each tool a learned embedding, similar to the embedding used to represent a word or token.

When the relevant tool token is activated during generation:

1. The model pauses its ordinary text generation.
2. It selects the tool.
3. It generates the required arguments.
4. It sends the call to an external model or execution system.
5. The external system executes the tool.
6. The result is returned to the language model.
7. The model resumes its original generation.

For example, during a mathematical problem, the model may activate a token corresponding to a greatest common divisor (GCD) function. The system then performs the calculation and returns the result.

The lecture describes this as a cycle involving reasoning, tool activation, and reinsertion of the result into the generation process.

### 9.1 Synthetic data and tool embeddings

The approach uses synthetic data to construct training examples and learn the embeddings associated with specific tools.

### 9.2 Single-hop versus multi-hop performance

The lecture highlights a large difference between single-hop and multi-hop tool use.

- **Single-hop:** The agent needs to use one tool.
- **Multi-hop:** The agent needs to use a sequence of tools, with later calls potentially depending on earlier results.

The lecture reports single-hop values around 0.7 or 0.5, while multi-hop values are much lower, around 0.03 or 0.09, for the illustrated results.

### 9.3 Why is multi-hop tool use difficult?

In response to a student question, the lecturer gives two main explanations:

1. **A much larger search space:** Each additional step introduces more choices. The number of possible tool sequences grows rapidly.
2. **Limited training examples:** Many training examples involve only one tool. Real multi-step tool-use sequences are less well represented.

The lecturer identifies the large search space as the main challenge.

---

## 10. Scaling Tool Use: ToolLLM and ToolBench

Early systems such as Toolformer used a small number of tools. Modern agents need to work with much larger tool collections.

The lecture introduces **ToolLLM** and its associated dataset, **ToolBench**, as an approach to scaling tool use to more than 16,000 APIs.

### 10.1 Collecting API descriptions

The system first collects a large number of APIs that are available online.

These API descriptions provide the candidate tools and their interfaces.

### 10.2 Generating synthetic user requests

A capable model such as ChatGPT is prompted to act as a user.

For a given API, it is asked to generate a user request that would naturally require that API, together with the relevant inputs and outputs.

This produces synthetic examples of users asking for tasks that can be completed using the available tools.

### 10.3 Generating tool-use solution paths

The system then asks the capable model to solve those requests using the available tools.

If one tool does not work, the model may try another. The process creates a tree of possible solution paths for complex user requests.

The resulting dataset is called **ToolBench**.

### 10.4 Fine-tuning a smaller model

The generated solution data is then used to fine-tune a Llama model through supervised fine-tuning (SFT).

The resulting model is referred to in the lecture as **ToolLlama**.

At inference time, the system receives a user instruction, identifies or retrieves relevant APIs, and passes the available tools to ToolLlama. The model then generates tool calls and produces a final answer.

### 10.5 A newer form of distillation

A student observes that this resembles distillation.

The lecturer clarifies that the process is not the classical form of knowledge distillation associated with Geoffrey Hinton. Instead, it is a newer approach in which a highly capable model generates task solutions or tool-use demonstrations, and a smaller model is fine-tuned on those examples.

The lecturer stresses that the synthetic examples need not expose the teacher model’s private internal reasoning. The teacher can be asked to perform a clearly defined task and provide the operational steps or tool calls needed to complete it.

The resulting synthetic dataset can then be used to train a smaller model.

---

## 11. Gorilla: Reducing API-Call Hallucinations

The lecture next introduces **Gorilla**, a Berkeley system intended to connect LLMs with many APIs and reduce incorrect tool calls.

The lecturer describes a collection of approximately 1,600 APIs, including APIs associated with:

- Hugging Face.
- PyTorch Hub.
- TensorFlow Hub.
- Other machine-learning and AI services.

### 11.1 The API hallucination problem

The lecture gives an example in which a model is asked to convert speech to text.

The model may invent an API or use incorrect parameters. For example:

- It may refer to an ASR model or source parameter that does not exist.
- It may call a translation model even though the user requested speech recognition.
- It may choose a library that is similar in name or purpose but is not the correct one.

These are examples of API-call hallucinations. The model may produce something that looks plausible but does not correspond to a valid API.

### 11.2 Building an API database and synthetic instructions

Gorilla collects API descriptions and represents API calls in structured JSON form.

GPT-4 is used to generate synthetic instruction data containing:

- A user query.
- The tool or API that should be used.
- The relevant call information.

The model is then trained using this data.

### 11.3 Retrieval-aware training

The lecture explains that simply training on correct API documentation may not be sufficient.

If a model is always given correct documentation, it may learn to copy the supplied information without learning how to distinguish correct documentation from incorrect or irrelevant documentation.

Gorilla therefore uses a retrieval-aware training approach. During instruction tuning, the model is exposed to both correct and incorrect retrieved documentation. The goal is to teach it to recognise whether the retrieved API information is valid before generating a call.

At inference time, the model can examine the available API information, select a suitable tool, generate the call, and return the execution result.

### 11.4 Abstract Syntax Trees for API-call evaluation

Exact string matching is often too strict for evaluating generated API calls. Small differences in versions or formatting can make two calls look different even when their structure is similar.

The lecture describes converting a generated API call into an **Abstract Syntax Tree (AST)**.

The generated call is parsed into a tree representation and compared with the tree constructed from the actual API database.

This supports more structural evaluation:

- If the relevant structure does not exist in the API database, the model may have hallucinated an API.
- If a node or parameter is incorrect, the call can be identified as invalid.
- A structurally valid call can be distinguished from one that refers to a nonexistent interface.

The lecture reports that Gorilla performs better than the baseline models in the illustrated zero-shot comparison, with lower API-call hallucination and higher accuracy.

---

## 12. From Training Models to Standard Tool Interfaces

The previous approaches largely focus on changing the model so that it learns how to use tools.

This creates a scaling problem.

If new APIs and tools appear every day, a model may need to be retrained or have its tool representations updated. That is expensive and inflexible.

The lecture proposes a different approach:

> Instead of training every model to know every tool in advance, describe tools through a standard interface so that different models and applications can discover and use them at runtime.

This is a shift from a model-training perspective to an industry and interoperability perspective.

The lecture introduces three generations of interfaces:

1. REST APIs.
2. Function calling.
3. Model Context Protocol (MCP).

---

## 13. Generation 1: REST APIs

REST APIs are widely used interfaces originally designed primarily for software developers and applications.

They commonly use HTTP requests.

For example, to retrieve weather information for Stanford, a client may send a GET request to a weather endpoint with the relevant location parameters.

The server responds with an HTTP status code. A status code of 200 indicates success, and the response body contains the requested information, such as the temperature.

### 13.1 Common HTTP methods

The lecture identifies the common methods:

- `GET`
- `POST`
- `PUT`
- `DELETE`

These methods provide a limited vocabulary of operations.

### 13.2 REST and LLMs

A model can be given REST documentation in textual form, but it must understand:

- Endpoint names.
- URL parameters.
- Request formats.
- Response formats.
- The meaning of the available operations.

The model therefore needs to know quite a lot about the specific API before it can use it correctly.

---

## 14. Generation 2: Function Calling

The second generation is structured **function calling**.

The lecture notes that OpenAI introduced a widely adopted form of this approach around the summer of 2023, after which many other companies adopted similar conventions.

Instead of asking the model to construct an arbitrary URL or free-form request, the application provides a structured tool definition, commonly expressed using a JSON schema.

The tool definition describes:

- The function name.
- Its purpose.
- The arguments it accepts.
- The expected argument types and structure.

The model then returns the function name and arguments in a structured format. The application validates the call, executes the function, and returns the result to the model.

### 14.1 Why function calling helps

Structured function calling is easier for models and applications to handle than unconstrained free-form text.

It also allows the application to validate whether the model has supplied the required arguments in the expected format.

The lecture notes that structured JSON output was also useful as a prompt-engineering technique in early LLM applications. Asking a model to return a defined JSON structure could make the output more predictable than asking for free-form text.

### 14.2 Limitations

Function calling still requires a tool schema.

When a new tool is added, its function definition and JSON schema must be supplied or updated. This can become difficult to manage when many applications and models need to use many different tools.

---

## 15. Generation 3: Model Context Protocol (MCP)

The third generation discussed is the **Model Context Protocol (MCP)**.

MCP is presented as a common protocol between AI applications and tools or data sources.

The lecture describes a setup in which:

- AI applications act as hosts.
- MCP provides a standard communication layer.
- MCP servers expose tools and data sources.

Examples of hosts or AI applications include chat applications, cloud desktop environments, IDEs, and other AI-enabled applications.

Examples of server-side resources include:

- Local files.
- Databases.
- Slack.
- Developer tools such as Git.
- Remote services.

The intended benefit is that a tool server can be implemented once and reused by many different hosts.

### 15.1 A simple comparison

The lecturer summarises the three approaches in the following way:

| Interface | Basic idea |
|---|---|
| REST | Human-readable API documentation and HTTP requests |
| Function calling | Structured function definitions, commonly represented with JSON schema |
| MCP | A shared protocol that allows different AI applications to discover and use tools |

MCP is intended to reduce the need for every AI application to implement a separate integration for every tool.

### 15.2 MCP architecture and terminology

The lecture introduces three important terms.

#### MCP host

The **host** is the AI application that the user interacts with. The lecture gives a cloud desktop application as an example.

#### MCP server

The **server** provides tools or access to resources. Examples include a local filesystem, a database, or a remote service.

#### MCP client

The **client** is the connection object created by the host for a particular server.

The client handles communication with the server, including:

- Establishing the connection.
- Performing the handshake.
- Requesting the available tools.
- Sending tool calls.
- Returning results.

The lecture emphasises that a host may have several clients, each connected to a different server. Four clients therefore mean four connections, not necessarily four users.

For example:

- Server A may provide filesystem access.
- Server B may provide database access.
- Two separate clients may connect to Server C.

The host does not need to understand the internal details of each filesystem or database. It only needs to communicate through the common MCP protocol.

### 15.3 Discovering tools at runtime

Once a client-server connection has been established, the host needs to know what tools are available.

Rather than training a model in advance to recognise every tool, the client can ask the server for its available tools.

The lecture refers to this as `tools/list`.

The server returns a list of tool definitions. Each tool has information such as:

- A name.
- A description.
- An input schema, commonly expressed in JSON.

The model or host can then inspect the descriptions and decide which tool is suitable for the current task.

### 15.4 Calling a tool

After selecting a tool, the client can request its execution. The lecture refers to this operation as `tools/call`.

The process is:

1. Select the tool by name.
2. Supply arguments that satisfy the tool’s input schema.
3. Execute the tool through the server.
4. Receive the result.
5. Return the result to the model so it can continue the task.

The lecturer stresses that developers do not need to manually write the low-level protocol messages shown in the lecture slides. MCP is a protocol, and implementations or libraries handle much of that communication. Developers define the tools and their specifications at a higher level.

---

## 16. MCP Example: A Course Learning Management System

The lecturer gives an example involving a course Learning Management System (LMS).

Suppose the course has APIs that support operations such as:

- Listing assignments.
- Retrieving assignment submissions.
- Publishing grades.

A developer can expose selected LMS operations through an MCP server. The lecture mentions a package called **FastMCP** as a way to define and expose such tools.

When an agent connects to the course’s MCP server, it can discover which tools are available. The server might report that the agent can list assignments, retrieve submissions, or publish grades.

However, not every user should necessarily have permission to publish grades.

### 16.1 Authentication and authorisation

The MCP server can sit between the agent and the underlying REST API.

It can check whether the incoming user or agent has permission to perform a particular operation.

The lecture also describes separation between credentials:

- The agent does not see the LMS token.
- The underlying API does not need to see the agent’s token.
- The MCP server mediates the interaction and enforces access controls.

This allows the system to expose only the tools that a user is authorised to use.

The important distinction is that **tool discovery and tool availability do not automatically imply permission to execute every tool**. Access control must still be enforced.

---

## 17. Tool-Use Datasets and Evaluation

The final part of the lecture introduces datasets and evaluation resources for tool use.

### 17.1 Berkeley Function-Calling Leaderboard

The lecturer mentions the **Berkeley Function-Calling Leaderboard** as a resource for comparing models on function-calling tasks.

The evaluation can include:

- Structural comparison of generated calls, including AST-based checks.
- Execution-based evaluation to determine whether the call produces the correct result.
- Scenario-based tests involving multi-step or multi-turn function calling.

The dataset includes a variety of practical use cases and scenarios.

It also includes cases where the correct behaviour is to say that no suitable tool is available or that the request cannot be handled. A good model should not invent a tool call when no appropriate tool exists.

### 17.2 ToolBench

ToolBench is the dataset discussed earlier in connection with ToolLLM.

It uses synthetic data generated with the assistance of a capable model. It includes user requests, tool-use sequences, and solution paths.

The lecture presents it as a widely used resource for evaluating whether systems can select and use tools correctly.

### 17.3 TopBench and simulated user-agent interaction

The lecture also discusses a benchmark referred to in the transcript as **TopBench**.

The setup includes a simulated client interacting with an agent. For example, a client may want to cancel or change a flight. The agent must identify and execute the correct tool calls to complete the request.

This evaluates tool use in the context of a user-agent interaction rather than only testing whether the model can generate a single API call.

### 17.4 Pass@k versus Pass^k

The lecture contrasts two evaluation metrics.

#### Pass@k

Pass@k asks whether at least one of \(k\) attempts succeeds.

If a model is allowed several attempts and succeeds once, the task counts as passed.

This can be useful for evaluating whether a model can solve a problem at least once.

#### Pass^k

For interactive systems, the user expects the system to work reliably. A user is unlikely to tolerate repeatedly trying the same request until one attempt succeeds.

The lecture therefore introduces **Pass^k** as a stricter reliability measure. It asks whether all \(k\) attempts succeed.

The distinction is:

- **Pass@k:** At least one of the attempts succeeds.
- **Pass^k:** Every one of the attempts succeeds.

These metrics can show very different performance trends. A system may have a reasonable Pass@k score while still having poor consistency across repeated attempts.

For agentic systems that interact with users and execute multi-step actions, reliability and consistency are particularly important.

### 17.5 Benchmark evolution

The lecturer notes that the benchmark ecosystem has expanded over time. In addition to earlier versions, newer benchmarks and evaluation suites have appeared, including names mentioned in the lecture such as:

- Tool-related benchmarks.
- TopSquareBench.
- TopKnowledge.
- TopVoice.

The lecture closes by encouraging students to explore these resources when studying tool use and agent evaluation.

---

## 18. Key Takeaways

1. **RAG is useful but imperfect.** Retrieval does not guarantee that a model will use the retrieved information correctly.
2. **Position matters.** The Lost in the Middle effect shows that models may overlook relevant information placed in the middle of long contexts.
3. **More context is not always better.** Increasing the number of retrieved documents can overwhelm the reader and reduce effective use of evidence.
4. **Citations must be verified.** A citation generated by an LLM can itself be hallucinated.
5. **LLMs have capability limits.** They can struggle with exact computation, long multi-step tasks, current information, private data, and non-linguistic interfaces.
6. **Tools extend model capabilities.** A model can delegate work to calculators, search systems, APIs, databases, specialist models, browsers, and other services.
7. **Tool use must be learned or exposed clearly.** The model needs to choose the right tool, generate valid arguments, and incorporate the result.
8. **Toolformer introduced a learning-based approach.** It identifies useful insertion points, samples and executes candidate calls, and filters them based on their effect on model loss.
9. **Multi-hop tool use is harder than single-hop use.** The search space grows rapidly, and training data often contains too few multi-tool examples.
10. **ToolLLM and ToolBench scale tool use.** Synthetic user requests and solution paths can be used to fine-tune smaller models for large tool collections.
11. **Gorilla addresses API hallucinations.** Retrieval-aware training and AST-based structural evaluation help distinguish valid API calls from invented or malformed ones.
12. **Standard interfaces improve interoperability.** REST, function calling, and MCP represent different ways of exposing tools to software and AI systems.
13. **MCP supports runtime discovery.** A host can discover tools exposed by servers and call them through a shared protocol.
14. **Security remains essential.** Tool availability must be combined with authentication and authorisation checks.
15. **Agent evaluation must measure reliability.** Pass@k and Pass^k capture different notions of success, and consistent performance matters for real user-facing agents.

---

## 19. Terminology Reference

| Term | Meaning in this lecture |
|---|---|
| RAG | Retrieval-Augmented Generation; retrieve external information and use it during generation |
| Lost in the Middle | Reduced ability to use relevant information when it appears in the middle of a long context |
| Position bias | Performance dependence on where information appears in the input sequence |
| Needle in a Haystack | Evaluation that places a relevant fact inside a long context and tests whether the model can retrieve it |
| Tool | An external function or service that a model can invoke through a defined interface |
| Tool call | A model-generated request to execute a tool, including its arguments |
| Toolformer | A research system that trains language models to decide when and how to use APIs |
| ToolkenGPT | A research approach that represents tools using learned token-like embeddings |
| ToolLLM / ToolLlama | A tool-use model trained using large-scale tool-use data |
| ToolBench | A dataset and benchmark built around tool-use requests and solution paths |
| Gorilla | A system for connecting LLMs to APIs and reducing API-call hallucinations |
| AST | Abstract Syntax Tree; a tree representation of structured code or calls |
| REST | An API architectural style commonly using HTTP methods and endpoints |
| Function calling | A structured way for a model to request execution of a defined function |
| MCP | Model Context Protocol; a common protocol for AI applications to discover and use tools |
| MCP host | The AI application that connects to MCP servers |
| MCP server | A service that exposes tools or data sources |
| MCP client | The connection component used by a host to communicate with a server |
| `tools/list` | MCP operation used to discover available tools |
| `tools/call` | MCP operation used to invoke a selected tool |
| Pass@k | At least one successful result among \(k\) attempts |
| Pass^k | All \(k\) attempts succeed |

---

## 20. Closing

The lecture’s central message is that an LLM becomes substantially more capable when it can use external tools. However, tool use introduces its own engineering challenges: choosing the right tool, generating valid calls, handling execution failures, scaling to large tool collections, enforcing permissions, and evaluating reliability.

The progression described in the lecture moves from teaching a model to use a small set of tools, to training on large synthetic tool-use datasets, and finally to standard protocols that allow many models and applications to discover and reuse tools at runtime.
