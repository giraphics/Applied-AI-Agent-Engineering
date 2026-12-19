# CS329Z – AI Agent Engineering
## Chapter 2: Large Language Models — Architecture, Training, Inference, and Agent Applications

> **Translation note:** This chapter is an organised English rendering of the supplied Arabic lecture transcript. It preserves the lecturer’s sequence, concepts, examples, and technical terminology while smoothing obvious speech-to-text errors. It is not a verified verbatim transcript of an original English recording. Some names and numerical claims are reproduced as they appear in the transcript and have not been independently fact-checked.

---

## 1. Lecture introduction and learning objectives

The second lecture in CS329Z, *AI Agent Engineering*, introduces large language models (LLMs). The lecturer presents the subject as a three-layer stack:

1. **LLM engineering:** distributed training, GPU kernels, matrix multiplication, scaling laws, and post-training.
2. **LLM adaptation:** adapting a model to a particular context or environment through fine-tuning, distillation, in-context learning, and low-rank adaptation.
3. **Applications:** systems built on top of LLMs, including agents, chatbots, and retrieval-augmented generation (RAG).

The course mainly focuses on the application layer, while providing enough understanding of the underlying architecture to make informed engineering decisions.

The lecture aims to explain the major design decisions involved in training and running modern LLMs, and how those decisions create practical constraints. Understanding attention mechanisms, KV caching, and context-length limitations helps developers choose an appropriate model for an agent application.

The lecture is organised around four themes:

- What is a language model?
- Language-model architecture.
- Language-model training.
- Inference and LLMs designed for agentic use.

## 2. What is a language model?

A language model assigns a probability to a sequence of tokens. Using the chain rule, the probability of a sequence can be expressed as the product of the probability of each token conditioned on all preceding tokens:

\[
P(x_1,\ldots,x_n)=\prod_{t=1}^{n}P(x_t\mid x_1,\ldots,x_{t-1})
\]

In practice, systems commonly work with log probabilities because multiplying many very small probabilities can create numerical-stability problems.

A language model therefore estimates how likely a text sequence is. It can use those probabilities both to evaluate sequences and to generate new text.

### 2.1 Generative and discriminative models

A discriminative model learns to distinguish between classes. For example, a classifier may learn a decision boundary between images of cats and images of dogs.

A generative model learns a probability distribution over possible inputs. It can assign probabilities to data and generate samples from that distribution.

The distinction can be subtle when discussing language models. A language model predicts probabilities over possible next tokens, but it can also assign a probability to a complete token sequence. The lecturer therefore describes language models as generative.

## 3. Generating text: sampling and decoding

Suppose the current sequence is:

> “The class was about ...”

The model calculates a probability for every possible next token in its vocabulary. A token is selected, appended to the sequence, and the process repeats.

The vocabulary is a fixed set of token units. Tokens are not necessarily complete words: a tokenizer may divide text into smaller pieces. The transcript mentions a vocabulary size of approximately 128,000 as an example of a model-specific design choice.

### 3.1 Decoding strategies

- **Greedy decoding:** always selects the highest-probability next token. It is predictable but can produce repetitive or less varied output.
- **Top-k sampling:** restricts selection to the k highest-probability tokens, then samples from that set.
- **Top-p sampling (nucleus sampling):** selects the smallest set of likely tokens whose cumulative probability reaches a chosen threshold, then samples from that set.
- **Beam search:** maintains several candidate continuations rather than committing to a single token at each step. It can explore multiple possible sequences, but requires additional computation and memory.

The appropriate strategy depends on the task. Mathematics and programming may benefit from more predictable output, while creative writing may benefit from greater diversity. Beam search can be more expensive.

### 3.2 Temperature

Temperature controls the sharpness of the next-token probability distribution. The model divides its logits by the temperature before applying softmax and normalising the probabilities.

- Lower temperature makes the distribution sharper and favours high-probability tokens.
- Higher temperature makes the distribution flatter and allows less likely alternatives to be sampled more often.

Temperature is generally an inference-time setting rather than a parameter learned during ordinary language-model pretraining. It can also affect the variability of reasoning-model outputs.

## 4. A brief history of language-model architectures

The lecture gives a high-level timeline:

- **N-gram models:** estimate probabilities from counts of token sequences.
- **Neural language models (around 2003):** use neural networks to model language.
- **Recurrent neural networks (around 2010):** process sequences step by step.
- **LSTMs (around 2014):** improve the handling of longer-range dependencies in recurrent models.
- **Transformers (2017):** introduced in the paper *Attention Is All You Need* and became the foundation of most modern LLMs.

The lecture concentrates on Transformers rather than covering the earlier architectures in detail.

## 5. Transformer architecture

The original Transformer is an encoder–decoder architecture. The encoder processes the input and produces representations; the decoder uses those representations to generate output.

Many modern LLMs use a **decoder-only Transformer**. The lecture explains the main components of a decoder block.

### 5.1 Token embeddings and positional information

The input tokens are converted into vectors using an embedding table. The model also needs information about token order. Positional information is therefore incorporated into the token representations.

Without positional information, the architecture would have difficulty distinguishing sequences that contain the same tokens in different orders.

### 5.2 Self-attention: queries, keys, and values

The model projects the input representations into three sets of vectors:

- **Queries (Q)**
- **Keys (K)**
- **Values (V)**

These are produced using learned weight matrices. Attention scores are calculated by comparing queries with keys. The scores are scaled, a causal mask is applied where required, and softmax converts them into attention weights. Those weights are then used to combine the value vectors.

In simplified form:

\[
\operatorname{Attention}(Q,K,V)
=\operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}+M\right)V
\]

Here, \(M\) represents the attention mask. The scaling factor helps control the magnitude of the scores.

### 5.3 Causal attention masking

A decoder-only language model must not use future tokens when predicting the next token. During training, the full training sequence is available, but inference must behave as though future tokens are unknown.

A causal mask prevents a position from attending to later positions. This ensures that the model cannot use the answer token itself to predict that same token, and keeps training consistent with autoregressive generation.

### 5.4 Residual connections and feed-forward layers

The attention output is projected back into the model representation space and combined with the input through a residual connection. Layer normalisation and a feed-forward network are also part of the Transformer block.

Residual connections help information and gradients flow through deep networks.

### 5.5 Multi-head attention

Rather than using only one attention operation, Transformers use multiple attention heads. Each head can learn a different representation or relationship among tokens. Their outputs are concatenated and projected to produce the block output.

A Transformer language model stacks many such blocks. A language-model head then maps the final hidden representations to vocabulary-sized logits, from which next-token probabilities are calculated.

## 6. Attention versus recurrence

The lecture compares the computational properties of attention and recurrent architectures.

- Recurrent models process tokens sequentially, giving a sequential dependency that grows with sequence length.
- Transformer attention can process the positions of a training sequence in parallel, which is valuable for GPU training.
- Standard self-attention has a cost that grows quadratically with sequence length, making very long contexts expensive.

The original Transformer comparison table described models that would be considered small by current LLM standards. The important point is the architectural trade-off: parallel processing is powerful, but full attention becomes costly as context length increases.

## 7. Linear attention and long-context trade-offs

Linear-attention approaches modify the attention computation to reduce its dependence on sequence length. The lecture describes removing the conventional softmax form so that matrix operations can be rearranged and accumulated into a compact state.

The intended benefits include:

- Lower memory requirements.
- More efficient processing as the sequence grows.
- A fixed-size state representation in some approaches.

The trade-off is that a compact state must summarise information from the previous sequence. This can make precise retrieval from very long contexts more difficult than with full attention, where a token can directly attend to earlier tokens.

The lecture contrasts standard attention with architectures such as RWKV and Mamba, and discusses combining linear-attention layers with occasional global-attention layers. A hybrid design can retain efficient processing while allowing some layers to access a broader context.

The lecturer also refers to a contemporary model architecture (transcribed as “Kimmy K3”) as an example involving linear attention, feed-forward components, multi-head attention over latent representations, and gating. The exact model name is retained as heard in the supplied transcript.

### 7.1 Why this matters for agents

Agents may accumulate long histories, tool outputs, documents, and intermediate reasoning. Inference efficiency and context handling therefore become important design constraints.

Understanding an architecture’s strengths and limitations helps an engineer decide whether it is suitable for an agent that needs long-context retrieval, fast generation, or both.

## 8. Training language models

### 8.1 The training objective and cross-entropy loss

During training, the model receives a sequence and learns to predict the next token. For each position, the training data identifies the correct next token.

The loss penalises the model when it assigns a low probability to that correct token. The lecture describes this as negative log-likelihood, commonly implemented as cross-entropy loss.

A model improves by updating its weights to reduce this loss over the training data.

### 8.2 Pretraining data preparation

Large-scale pretraining commonly begins with web data. A typical preparation pipeline includes:

1. Collect web pages, often from large crawls such as Common Crawl.
2. Extract readable text from HTML.
3. Detect language and filter for the target language or languages.
4. Apply quality filters, such as checks on text length and unusual character distributions.
5. Remove duplicate or near-duplicate documents.
6. Apply model-based quality filtering.
7. Combine the resulting material into a training dataset.

The lecture uses DCLM as an example of an effort to build high-quality training data. It notes that only a small fraction of the original crawled material may remain after filtering; the transcript gives approximately 1.4% for the example discussed.

Training corpora can include much more than ordinary web pages. The lecture mentions academic material, conversations, code, and other sources, including the dataset known as *The Pile*.

### 8.3 Data mixtures and intermediate training

Training data sources can be mixed using chosen proportions. For example, a training mixture may allocate different weights to general web text, code repositories, and domain-specific material.

The mixture can change during training. An intermediate stage may place greater emphasis on a target domain, such as mathematics or business software. Including some target-domain data earlier may also help later adaptation.

The lecture uses the open language-model initiative “Marin” as an example of changing data mixtures between pretraining and a later training stage.

## 9. Post-training and alignment

### 9.1 Supervised fine-tuning

Instruction fine-tuning teaches a model to respond to instructions in a desired format and style. Training examples contain prompts and high-quality target responses.

This differs from broad pretraining: the examples are selected to teach the model how it should behave as an assistant.

### 9.2 Learning from human preferences

The lecture outlines the general process associated with InstructGPT:

1. Collect prompts and human-written example responses.
2. Use these examples for supervised fine-tuning.
3. Generate multiple candidate responses to prompts.
4. Ask people to compare or rank the responses.
5. Train a reward model to predict human preferences.
6. Use reinforcement learning to encourage responses that receive higher predicted rewards.

The lecturer highlights limitations of human feedback:

- Human preferences can be inconsistent over time.
- Different people prefer different styles and answers.
- Optimising for approval can encourage sycophancy or excessive agreeableness.
- Human evaluation and data-labelling work raise questions about reliability, working conditions, and ethical sourcing.

### 9.3 Reinforcement learning with verifiable rewards

Some tasks have outcomes that can be checked objectively. For mathematics, a system can verify whether an answer is correct. For programming, it can run tests and determine whether the solution passes.

In these cases, reward can be based on verifiable results rather than a model predicting what a person might prefer.

### 9.4 Training agents using software tasks

The lecture describes a method for creating programming-agent training environments:

1. Collect software repositories from GitHub.
2. Check that each repository can be installed and run.
3. Package the environment, for example as a Docker image.
4. Introduce bugs or reverse changes to create tasks.
5. Generate a task description asking an agent to fix the problem.
6. Evaluate the proposed solution using the repository’s tests.

This creates synthetic but testable coding tasks. The transcript reports an example in which a 32-billion-parameter Qwen 2.5 model improved from roughly 9% to around 40% on a verified SWE-bench-style benchmark. These figures are reproduced from the lecture transcript and are not independently verified here.

For long-running tasks, training can use environments that require an agent to complete multi-step work. The lecturer notes that programming is a particularly common domain because repositories and tests make it relatively practical to create and evaluate such environments.

## 10. Inference: prefill and decode

The lecture then moves from training to the systems side of inference, particularly GPU performance.

### 10.1 GPU performance: compute-bound and memory-bound work

A GPU has high parallel-computation capacity. Its performance is influenced by:

- **Peak floating-point operations per second (FLOPS):** the maximum theoretical compute throughput.
- **Memory bandwidth:** how quickly data can be transferred to and from memory.

An operation is compute-bound when computation is the bottleneck. It is memory-bound when moving data is the bottleneck. The roofline model is a way of reasoning about these limits.

### 10.2 Prefill

During prefill, the model processes the prompt that the user has supplied. The prompt’s tokens are already available, so they can be processed together in a parallel forward pass.

This stage involves substantial matrix computation and is often compute-bound.

### 10.3 Decode

After prefill, the model generates output one token at a time. Each new token depends on the preceding context.

The model does not need to recompute every earlier key and value representation from scratch. It stores them in the **KV cache** and reuses them when generating subsequent tokens.

During decode, the amount of stored key/value information grows with the generated sequence. The work can become memory-bandwidth-bound because the model repeatedly needs to access the cached information.

Two useful performance measures are:

- **Time to first token:** how long it takes to produce the first output token.
- **Time per output token:** the generation latency for subsequent tokens.

### 10.4 Speculative decoding

Speculative decoding uses a smaller, faster draft model to propose several tokens. A larger target model then evaluates those proposed tokens.

The target model checks whether the proposed tokens are acceptable under the chosen decoding strategy. If a proposal is rejected, generation continues from the appropriate point using the target model.

The goal is to improve throughput by allowing the larger model to process multiple candidate positions together, rather than performing every generation step separately.

The lecture notes that acceptance rates vary by task. Code may be more predictable than free-form summarisation, for example, so draft tokens may be accepted at different rates.

## 11. Inference-time scaling and reasoning

The lecture moves on to the idea of spending additional computation at inference time to improve an answer. This is distinct from simply making the pretrained model larger.

The transcript’s discussion indicates that reasoning systems can use additional inference-time work, such as exploring or checking candidate solutions. The precise details of this section are less complete in the supplied transcript than the surrounding sections, so this chapter does not add a more detailed algorithmic account than the source supports.

## 12. Structured inputs and outputs

LLMs are increasingly used inside compound systems that call tools and exchange data with other software. These systems need predictable interfaces.

### 12.1 Constrained decoding

A system can constrain the model to produce a required format, such as JSON with specified fields.

The lecture describes using a finite-state-machine approach, including techniques associated with SGLang. If the next output token is already determined by the required format, the system can emit it without asking the model to choose it. The model is invoked when a genuine choice remains.

This can improve format correctness and reduce unnecessary model computation.

### 12.2 DSPy signatures

The lecture gives DSPy signatures as another way to specify structured inputs and outputs. For example, a system may accept a message and request structured fields such as:

- Name
- Email address
- Intent

A signature makes the expected input and output structure explicit. Frameworks can then construct prompts and use constrained-generation facilities to obtain the desired representation.

### 12.3 Classification and tool selection

An LLM can also be used as part of a system that selects from a limited set of possible outputs. For example, a model may classify sentiment as positive or negative, or select one action from a fixed list.

Tool calling is a particularly important case. The model must produce a tool name and arguments in a form that the surrounding application can parse and execute. If the output cannot be parsed reliably, the application cannot call the intended tool.

## 13. Context engineering

The lecture distinguishes prompt engineering from the broader idea of context engineering.

Prompt engineering focuses on how an instruction is phrased. Context engineering considers the entire information package supplied to the model and how that information is organised, selected, and maintained.

An agent’s context may include:

- System instructions.
- Conversation history.
- Memories.
- Tool-call results.
- Retrieved documents or search results.
- User-provided files and other attachments.

### 13.1 Why not put everything into the context?

More context is not always better. Long contexts can be expensive, and model performance may degrade as the context grows. The lecture refers to long-context retrieval benchmarks, including “Ulong”, where models may perform worse as more documents are added.

The practical lesson is to select and structure relevant information rather than indiscriminately adding everything.

### 13.2 Practical context-engineering principles

**Avoid tool and context bloat.** A small, focused toolset may outperform a system with many unnecessary tools. The lecture discusses a comparison involving Codex, Claude Code, and the open-source Pi agent, whose core tools include reading, writing, editing, and Bash.

**Use retrieval.** Search relevant memories or documents and include only the most useful results in the active context.

**Append information sequentially where possible.** Inserting a new document at the beginning of an ongoing conversation can shift token positions and invalidate cached key/value states. Appending new material is often more cache-friendly.

**Evaluate context designs experimentally.** Test alternative formats and arrangements, such as Markdown versus YAML, and compare their effect on the task rather than relying only on intuition.

### 13.3 Context compression

As an agent works, its conversation and tool history can become very long. A system may therefore compress the context, retaining a summary or selected information.

Compression is risky if important instructions are discarded. The lecture gives an example of an agent asked to read an entire email inbox and obtain confirmation before deleting messages. If compression removes the confirmation requirement, the agent may act unsafely.

The key lesson is that context compression must preserve critical constraints and instructions, not merely summarise the general topic.

## 14. Recursive language models

The final topic is recursive language models, presented as a different approach to handling long contexts.

The central idea is to make the prompt or context available as part of an external environment, such as a variable in a code environment. The model can inspect or process portions of that context and call another LLM query, potentially through a sub-agent.

A recursive structure can therefore:

1. Keep a large prompt or document outside the immediate model context.
2. Select and process relevant sections.
3. Delegate portions of the work to sub-queries or sub-agents.
4. Return only the information needed for the final answer.

This can help with long-context tasks because the model does not need to place the entire source material into one active prompt at once.

The lecturer refers to an example in which this approach improves GPT-5 mini’s performance on the Ulong benchmark, reportedly outperforming GPT-5 on that test. This is presented as a result discussed in the lecture, not as an independently verified comparison.

## 15. Key takeaways

1. A language model estimates probabilities over token sequences and generates text by repeatedly selecting next tokens.
2. Sampling choices such as greedy decoding, top-k, top-p, and temperature control the diversity and predictability of generation.
3. Modern LLMs are largely based on Transformer architectures, especially decoder-only models.
4. Self-attention uses queries, keys, and values; causal masking prevents access to future tokens during autoregressive generation.
5. Full attention supports direct interactions across a context but has quadratic sequence-length cost. Linear and hybrid approaches trade some retrieval capability for efficiency.
6. LLM training includes data preparation, pretraining, intermediate data mixtures, supervised fine-tuning, and preference or reinforcement-learning stages.
7. Verifiable rewards are useful for tasks such as mathematics and programming, where correctness can be checked.
8. Inference has distinct prefill and decode phases. The KV cache is central to efficient autoregressive generation.
9. Speculative decoding uses a smaller draft model to propose tokens that a larger model verifies.
10. Structured outputs and tool calls require reliable interfaces between the LLM and the surrounding software.
11. Context engineering is about selecting, structuring, updating, and compressing the information given to an agent.
12. Recursive LLM approaches can delegate processing of large contexts to sub-queries or sub-agents.

## 16. Glossary

| Term | Meaning |
|---|---|
| LLM | Large language model |
| Token | A unit of text processed by a language model; it may be a word or part of a word |
| Tokenizer | The component that converts text into tokens |
| Logit | An unnormalised model score for a possible next token |
| Softmax | A function that converts scores into a probability distribution |
| Temperature | A sampling parameter controlling the sharpness of the probability distribution |
| Top-k | Sampling restricted to the k highest-scoring tokens |
| Top-p | Sampling from the smallest set of tokens whose cumulative probability reaches p |
| Beam search | Search that maintains multiple candidate output sequences |
| Transformer | Neural-network architecture based on attention |
| Embedding | A vector representation of a token |
| Query, Key, Value | The three learned representations used in attention |
| Causal mask | A mask preventing a token from attending to future positions |
| Multi-head attention | Multiple attention operations whose outputs are combined |
| Linear attention | An attention approach designed to reduce sequence-length scaling costs |
| Cross-entropy loss | A loss function used to train next-token prediction |
| Pretraining | Broad initial training on large text datasets |
| Supervised fine-tuning | Training on examples of instructions and desired responses |
| RLHF | Reinforcement learning from human feedback |
| Verifiable reward | A reward based on an objectively checkable outcome |
| Prefill | Processing the input prompt before generation |
| Decode | Generating output tokens autoregressively |
| KV cache | Stored key and value representations reused during decoding |
| Speculative decoding | Drafting tokens with a smaller model and verifying them with a larger model |
| Constrained decoding | Restricting generation to a required format or grammar |
| Context engineering | Designing and managing the information supplied to a model |
| Context compression | Reducing a long context while attempting to preserve important information |
| Recursive LLM | An approach in which an LLM processes context through recursive calls or delegated sub-queries |

---

*End of Chapter 2.*
