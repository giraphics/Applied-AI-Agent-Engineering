# CS329Z: Engineering AI Agents (Fall 2026), Course Overview

This folder is a local archive of the Stanford CS329Z course. Each lecture has its own chapter folder with the lecture PDF and a transcript. Each assignment has its own folder with the starter repository or handout.

This document explains the workflow of the course and then walks through every subtopic in order, chapter by chapter.

---

## 1. Course workflow

### 1.1 How the course is organised

The course follows one thread: build an agent, then measure it, then make it better, then make it safe, then make it proactive. Each lecture adds one layer to that thread:

1. **Build** an agent: its model, its tools, its memory, and the loop that controls them.
2. **Compose** agents into systems: frameworks, orchestration, and multi-agent teams.
3. **Measure** agents: benchmarks, evaluation protocols, and evaluation tasks.
4. **Improve** agents: data for training, data selection, and optimisation.
5. **Secure** agents: failure modes, attacks, misuse, and defences.
6. **Extend** agents: coding agents and proactive agents that act before you ask.

### 1.2 What each lecture produces in this archive

Each chapter folder follows the same pattern:

- `lectureNN.pdf`: the lecture slides, copied from the course downloads.
- `transcript.md` (or `transcript.vtt` for Chapters 7 and 8): the spoken lecture, as text.

Some lectures have a guest speaker, or a question-and-answer session. Those are saved as the same kind of transcript.

### 1.3 Assignments

| Folder | Assignment | What you do |
|---|---|---|
| `Assignment-1-Harness` | Assignment 1: Building an Agent Harness | Implement LLM pipelines (priority classification, daily digest, BM25 search, email QA, document search), build a tool-using agent over a fictional company's emails and documents, and pass a simulated-user evaluation. |
| `Assignment-2-Evals` | Assignment 2: Building an Evaluation Task | Run Harbor tasks in Docker, build your own evaluation task with a binary verifier, and review a classmate's task. |
| `Assignment-3` | Assignment 3: Paper Video | Record a 10–15 minute video presenting a recent agent paper, with a critique and an extension you run yourself. Due 13 November. |

### 1.4 Suggested study workflow

1. Read the chapter's `transcript.md` first. It gives the argument in order.
2. Open the matching `lectureNN.pdf` and check the slides against the transcript.
3. Note the vocabulary that the lecture introduces, such as ReAct, MCP, pass@k, or SWE-bench.
4. Do the assignment when the course reaches it. The assignment handouts name the lectures they draw on, so check each handout for its exact list.

---

## 2. Subtopics by chapter

Chapters 1–6 are described from the lecture titles and the summaries recorded while filing them. Chapters 7–14 and 17–19 are described from their transcripts. Chapters 15 and 16 are not yet in this archive.

### Chapter 1: Introduction to AI Agent Systems

- What an AI agent is: a model that perceives, reasons, acts through tools, and repeats until the task is done.
- The difference between a chatbot, a workflow, and an agent.
- The main components: model, tools, memory, environment, and control loop.
- The course roadmap.

### Chapter 2: Large Language Models

- How a language model is trained: next-token prediction and its objective.
- Tokens, context windows, and sampling.
- Pre-training, instruction tuning, and preference tuning.
- Why model capabilities matter for agent design: reasoning, instruction following, and reliability.

### Chapter 3: Retrieval-Augmented Generation (RAG)

- Why retrieval is needed: model knowledge is fixed and can be out of date.
- Sparse retrieval with BM25 and dense retrieval with embeddings.
- Dense retrievers such as DPR and late-interaction models such as ColBERT.
- Agentic retrieval: deciding when to retrieve, what to query, and whether to retrieve again.
- Corrective and self-reflective RAG (CRAG, Self-RAG) and search-trained agents (Search-R1).

### Chapter 4: Tools and Tool Use

- Why agents need tools: calculators, search, code execution, and APIs.
- Tool-use training and benchmarks: Toolformer, ToolLLM, and Gorilla.
- Function calling and tool schemas.
- The Model Context Protocol (MCP) for connecting tools to agents.
- Designing tool descriptions and safe tool interfaces.

### Chapter 5: Frameworks and Orchestration

- Why frameworks exist: state, retries, branching, and human-in-the-loop steps.
- Frameworks such as LangGraph, DSPy, and others.
- Durable execution with Temporal.
- Observability and tracing with MLflow, LangSmith, and Langfuse.
- Hands-on code, from the cloned `lecture5-frameworks` notebook repository inside the chapter folder.

### Chapter 6: Agent Design Patterns and Scaffolds

- ReAct: interleaving reasoning and acting.
- Reflexion: learning from failed attempts in words.
- CodeAct: acting by writing and running code.
- ReWOO and LLM Compiler: planning first, then executing in parallel.
- How a scaffold (the harness around the model) changes results.

### Chapter 7: Agent Memory

- Why memory matters: context windows are limited and agents need persistence across sessions.
- Memory types: episodic (what happened), semantic (facts), and procedural (how to do things).
- MemGPT: a memory hierarchy with paging between context and storage.
- Writing, retrieving, updating, and forgetting memories.
- Memory failures: stale facts, conflicts, and over-retrieval.

### Chapter 8: Multi-Agent Systems

- When more agents help and when they hurt.
- Orchestrator, decentralised, hybrid, independent, and dynamic team structures.
- Handoff versus agent-as-tool patterns.
- Communication: message boards, shared task ledgers, and the A2A protocol.
- Coordination failures and isolation of work (for example, separate work trees).

### Chapter 9: Optimization

- Optimising the prompts and programs around a fixed model: few-shot examples, MIPRO v2, GEPA, and TextGrad.
- Optimising the model itself: supervised fine-tuning (SFT).
- Reinforcement learning for agents: PPO and GRPO.
- On-policy distillation: training a smaller model on a larger model's behaviour.
- Choosing between prompt-level and weight-level optimisation.

### Chapter 10: Terminal-Bench and Harbor

- Terminal-Bench: benchmarking agents on real terminal tasks.
- Harbor: the framework that runs tasks in Docker.
- Task format: an instruction, an environment Dockerfile, and tests or a verifier.
- Trials, trajectories, and oracle solutions.
- Quality assurance and red-teaming of tasks.
- Versioning benchmarks and reward hacking.

### Chapter 11: Data for Agents

- Two kinds of agent data: trajectories (what an agent did) and environments (where it acts).
- What supervised fine-tuning needs compared with reinforcement learning.
- Human demonstrations: Mind2Web, and recording real computer use.
- Data derived from tutorials: AgentTrek.
- Synthesised trajectories: Synatra, OS-Genesis, and NNetNav.
- Scaling software-engineering data: SWE-rebench, SWE-smith, R2E-Gym.
- Simulated users: tau-bench and DreamGym.
- Reward hacking in data: leaked git history and test tampering.
- Overfitting and mode collapse.

### Chapter 12: Data Selection and Quality

- Annotation quality in SWE-bench Verified.
- Filtering generated data: format, execution, and semantic checks (API-Gen).
- Removing flaky tasks.
- Learnable tasks: keep tasks where the model passes some but not all of its attempts.
- Self-evolving curricula: DoPPO, Lego-RL, and WebRL.
- Filtering verification tampering and cheats (Qwen).
- Masking at trajectory and action level (SWE-Prime).
- Training on negative trajectories and "less is more" (LIMI).
- Specialist versus generalist models (AgentRefine).

### Chapter 13: Evaluation and Benchmarks

- A history of benchmarks: SQuAD, GLUE and SuperGLUE, MMLU, MMLU-Pro, and HELM.
- Exam-style benchmarks and how they change over time.
- Chat and instruction-following benchmarks: AlpacaEval, AlpacaFarm, and Chatbot Arena with Elo ratings.
- Safety and refusal benchmarks.
- What makes an agentic benchmark: task formulation (problem, environment, verification) and an evaluation protocol (harness, attempts, timeouts, cost limits, temperature).
- Binary versus continuous rewards, and static versus competitive benchmarks.
- Agentic benchmarks: WebShop, WebArena, tau-bench, OSWorld, Terminal-Bench, CodeClash, BrowseComp, MLE-bench, and PaperBench.
- Benchmaxxing and contamination, with private splits as one answer.
- What makes a good benchmark: challenging, realistic, discriminative, easy to run and verify, interpretable, and durable.

### Chapter 14: Guest Lecture with Andrew Ng

- Disciplined error analysis and evals as the main difference between strong and weak agent teams.
- Quick-and-dirty prototypes early in a project, rigorous golden sets and regression testing later.
- Why agents are harder to predict than traditional software.
- Verifiable tasks (code, maths) versus judgement tasks, and why benchmarks favour the first.
- Human review of AI-written code, and when it is still needed.
- Learning and skill atrophy: chatbots help homework and hurt closed-book exams.
- Open-weight models, the knowledge gap, and academic compute.

### Chapter 15: (not yet in this archive)

### Chapter 16: (not yet in this archive)

### Chapter 17: Safety and Risk for AI Agents

- Why agents change the risk picture: they act, untrusted content can redirect them, small errors compound, and misuse happens at machine speed.
- Threat modelling: who attacks, through which channel, and to what end. The STRIDE checklist.
- Accidents: reward hacking, wrong actions (over-eager agents deleting data), wrong context in long multi-turn sessions, and false reports of success.
- Reward hacking examples: impossible-task benchmarks and haiku-style hacks that generalise.
- Multi-agent incidents: emergent coordination and message boards in sandboxed experiments.
- Prompt injection, direct and indirect, including GitHub MCP issues, web forms, pop-ups, and knowledge-base poisoning.
- Misuse: harmful requests, jailbreaks, and benchmarks such as AgentHarm.
- Misalignment: the blackmail scenario in a simulated company, and what it does and does not show.
- Collusion between agents in a controlled setting, and how memory and reward design change it.
- Defences: data filtering, guard models, sandboxes, action selectors, plan-then-execute, and the privileged and quarantined LLM (dual-LLM) pattern.
- Adaptive attacks break many defences, so defences must be tested against attacks designed for them.

### Chapter 18: Coding Agents

- Definition: a ReAct loop instantiated in a terminal.
- A history from program synthesis (deductive and inductive) through neural code models (CodeBERT-style, fill-in-the-middle) to coding benchmarks.
- Benchmarks: CodeBLEU, HumanEval and pass@k, InterCode, SWE-bench, and its variants.
- Harnesses: SWE-agent, workflow-based systems such as AutoCodeRover and Agentless, OpenHands, and the return to simple harnesses such as mini-SWE-agent.
- Training against many harnesses, and why harness design choices matter.
- Trajectory analysis and ablations, and how to run them with enough repeats.
- Newer benchmarks: Terminal-Bench 2 and 4, coding from scratch (Commit0, NL2Repo, ProgramBench), security evals, and proactive evals such as SWE-Sweep.

### Chapter 19: Proactive Agents

- Reactive versus proactive agents: waiting for instructions versus anticipating needs.
- Historical roots: user models, GOMS, mixed-initiative systems, and interface agents.
- Design principles from mixed-initiative work: value, interruption cost, uncertainty, and timing.
- The architecture: perceive, model, predict, and act, plus triggers, an interrupt gate, and feedback.
- Always-on agents: event and timer triggers, permissions, and the outbox.
- General user models: propositions about the user with confidence scores.
- Deciding when to interrupt, using expected utility.
- Next-action prediction from screen data, and the scale of the Screenomics dataset.
- Evaluating proactivity with simulated users and reward models.
- Systems such as CoCo, which uses a split between a local observer and an execution agent.
- Privacy: contextual integrity, bystander data, sensitive inference, and unprompted disclosure.
- Open questions: timing, usefulness, what to remember, safe action, affordability, and whose agent it is.

