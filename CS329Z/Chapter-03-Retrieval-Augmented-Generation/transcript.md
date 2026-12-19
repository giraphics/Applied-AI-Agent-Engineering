# CS329Z – AI Agent Engineering
## Chapter 3: Retrieval-Augmented Generation (RAG) and Agentic Retrieval

> **Translation note:** This chapter is an organised English rendering of the supplied Arabic speech-to-text transcript. It preserves the lecture's concepts, terminology, examples, and progression while correcting obvious transcription artefacts where the intended technical term is clear. It is not a verified word-for-word translation of an original English recording. Experimental figures and claims are presented as stated in the transcript and have not been independently fact-checked.

---

## 1. Lecture Introduction and Project Guidance

The lecture begins with guidance for the course project. Students should choose a topic they are genuinely interested in and then turn that interest into a well-defined agent task or research question.

When planning a project, consider:

- **The task and research question:** What should the agent do, and what question will the project investigate?
- **Data and APIs:** What information will the agent need? Which datasets, services, or APIs can it access?
- **Agent framework:** What framework or architecture will be used to implement the agent?
- **Evaluation:** How will the system's performance be measured?

Evaluation is especially important. A convincing demonstration is not enough. A project should be tested using multiple users, examples, or data points where appropriate. It should compare against meaningful baselines and report not only successful cases but also failure modes.

Useful evaluation dimensions include:

- Accuracy and task success.
- Robustness across different inputs and conditions.
- Safety and resistance to misuse.
- Cost and latency.
- Reliability and consistency.
- Prompt-injection vulnerability.
- Human–agent collaboration.
- Multi-agent behaviour, where applicable.

The main technical topic of this lecture is **Retrieval-Augmented Generation (RAG)**.

---

## 2. Why Retrieval-Augmented Generation?

A language model can produce a plausible answer even when it does not have the relevant facts. This is a problem when an answer must be grounded in current, private, specialised, or otherwise unavailable information.

The lecture illustrates this with a question about quiet office hours. A model might guess when the office is quiet. A retrieval-based system can instead consult queue logs and provide evidence—for example, that Tuesday at 4 p.m. had 14 people waiting, while Thursday at 9 a.m. had 3.

The distinction is important:

- A model relying only on its internal knowledge may generate a plausible answer.
- A retrieval-augmented system can search an external source and condition its answer on the retrieved evidence.

RAG therefore combines the language model's ability to understand and generate text with an information-retrieval system that supplies relevant material.

### 2.1 The classic retriever–reader architecture

A traditional open-domain question-answering system can be viewed as two stages:

1. **Retriever:** Search a large collection of documents and reduce it to a small set of candidate passages.
2. **Reader:** Read those passages and identify or generate the answer.

The retriever might search millions of documents but return only the top \(K\) candidates. The reader then processes this much smaller set.

This division makes the problem manageable: the reader does not need to inspect the entire corpus.

### 2.2 The RAG architecture

A typical RAG pipeline contains:

1. A **query encoder**, which converts the user's question into a representation suitable for retrieval.
2. A **document index**, containing representations of the documents or passages.
3. A **retrieval component**, which finds relevant documents, often using maximum inner-product search (MIPS) or a related nearest-neighbour operation.
4. A **generator**, which uses the question and retrieved evidence to produce an answer.

RAG combines two forms of memory:

- **Parametric memory:** Information encoded in the model's learned parameters.
- **Non-parametric memory:** External information stored in a retrievable corpus or index.

The external index can be updated without retraining the language model, which is one of the major advantages of this design.

### 2.3 RAG-Sequence and RAG-Token

The lecture distinguishes two ways of conditioning generation on retrieved passages:

- **RAG-Sequence:** A retrieved passage conditions the generation of an entire output sequence. The model considers candidate passages as alternative sources for the answer.
- **RAG-Token:** The model can use different retrieved passages when generating different tokens. Evidence can therefore influence generation at a finer granularity.

The central idea in both cases is that the generator is conditioned on retrieved non-parametric knowledge as well as its learned parameters.

---

## 3. Dense Passage Retrieval (DPR)

**Dense Passage Retrieval (DPR)** represents questions and passages as dense vectors and retrieves passages whose vectors are similar to the question vector.

### 3.1 Bi-encoder design

DPR uses two separate encoders:

- A **question encoder** maps a query to a vector.
- A **passage encoder** maps each document passage to a vector.

The passage vectors can be computed offline and stored in an index. At query time, the system encodes the question and compares its vector with the stored passage vectors.

A common scoring operation is the inner product:

\[
\operatorname{score}(q,p)=\mathbf{q}^{T}\mathbf{p}
\]

where \(\mathbf{q}\) is the query embedding and \(\mathbf{p}\) is a passage embedding.

The system retrieves the top \(K\) passages according to this score. In practice, an index is used to locate candidate passage vectors efficiently.

### 3.2 Training DPR

DPR is trained using a contrastive objective. The model should assign a higher score to a relevant passage than to irrelevant passages.

Training can use:

- **Positive passages:** Passages that contain the answer or are otherwise relevant to the question.
- **In-batch negatives:** Other passages in the same training batch that are not the positive passage for the current question.
- **Hard negatives:** Particularly challenging irrelevant passages, which can be obtained using a method such as BM25.

The transcript describes a contrastive loss that uses both in-batch negatives and hard negatives mined using BM25.

### 3.3 DPR compared with BM25

The lecture presents DPR as a strong retrieval method. In the reported comparison, DPR outperforms BM25 on four out of five datasets.

The transcript also discusses the effect of training-set size. It reports that DPR can become substantially better than BM25 with approximately 1,000 labelled question–passage pairs, and that more training examples generally improve performance. It further states that DPR trained with around 1,000–2,000 question–answer pairs can outperform an earlier end-to-end system called ORQA, even without extensive pretraining.

These are lecture-reported experimental observations, not independently verified results.

### 3.4 The limitations of lexical and dense retrieval

The lecture highlights complementary weaknesses:

- **BM25** is based on lexical matching. It can struggle when a question uses a paraphrase or semantically related wording that does not share the document's exact terms.
- **DPR** can capture semantic similarity, but it may miss exact matches that matter, such as specific codes, product identifiers, or numbers.

A practical system may need both.

---

## 4. Hybrid Retrieval and Reciprocal Rank Fusion

A hybrid retriever runs multiple retrieval methods—for example, BM25 and DPR—and combines their ranked results.

The challenge is that the raw scores produced by different retrievers are not necessarily on comparable scales. Directly adding those scores may therefore be inappropriate.

**Reciprocal Rank Fusion (RRF)** addresses this by combining the ranks of results rather than attempting to combine their raw scores. A document that appears near the top of several ranked lists receives a strong combined ranking.

A common form is:

\[
\operatorname{RRF}(d)=\sum_{r \in R}\frac{1}{k+\operatorname{rank}_{r}(d)}
\]

where \(R\) is the set of retrievers, \(\operatorname{rank}_{r}(d)\) is the rank of document \(d\) in retriever \(r\), and \(k\) is a smoothing constant.

The lecture notes that this approach does not require dataset-specific score calibration and can combine results from multiple retrieval systems.

---

## 5. Evaluating Retrieval Quality

The lecture introduces several retrieval metrics. These measure different aspects of whether relevant passages are found and how highly they are ranked.

### 5.1 Hit@K

**Hit@K** asks whether at least one relevant result appears among the top \(K\) retrieved results.

It is useful when finding any one relevant passage is sufficient.

### 5.2 Recall@K

**Recall@K** measures the proportion of all known relevant passages that appear in the top \(K\) results.

\[
\operatorname{Recall@K}
=
\frac{\text{Relevant items retrieved in top }K}
{\text{Total relevant items}}
\]

This is useful when a query may have several relevant passages and we want to know how many were recovered.

### 5.3 NDCG@K

**Normalized Discounted Cumulative Gain (NDCG@K)** accounts for both relevance and ranking position.

The basic DCG calculation gives more weight to relevant results near the top of the ranking and discounts results that appear lower down. NDCG normalises the score against the ideal ranking, known as IDCG.

One common formulation is:

\[
\operatorname{DCG@K}
=
\sum_{i=1}^{K}
\frac{2^{rel_i}-1}{\log_2(i+1)}
\]

\[
\operatorname{NDCG@K}
=
\frac{\operatorname{DCG@K}}{\operatorname{IDCG@K}}
\]

Here, \(rel_i\) is the relevance grade of the result at rank \(i\). The normalisation makes the score easier to compare across queries.

### 5.4 Mean Reciprocal Rank (MRR)

**Mean Reciprocal Rank (MRR)** focuses on the position of the first relevant result.

For each query, take the reciprocal of the rank of its first relevant result, then average across queries:

\[
\operatorname{MRR}
=
\frac{1}{|Q|}
\sum_{q \in Q}
\frac{1}{\operatorname{rank}_q}
\]

A first relevant result at rank 1 contributes 1; one at rank 2 contributes \(1/2\), and so on.

### 5.5 Choosing metrics

No single metric captures every aspect of retrieval quality:

- Hit@K checks whether a relevant result is present.
- Recall@K measures how much of the relevant material is recovered.
- NDCG@K rewards good ordering, especially near the top.
- MRR rewards systems that place the first relevant result early.

The lecture presents these metrics as practical tools for understanding retrieval experiments and comparing systems.

---

## 6. Bi-Encoders, Cross-Encoders, and Late Interaction

The lecture next compares several ways of representing and matching a query with a passage.

### 6.1 Bi-encoder

A bi-encoder processes the query and passage separately:

1. Encode the query.
2. Encode the passage.
3. Compare the resulting vectors.

The passage representation can be computed in advance, offline. This is a major efficiency advantage when a system has many documents.

However, the query and passage do not interact deeply during encoding. The final similarity score is based on their independently computed representations.

### 6.2 Cross-encoder

A cross-encoder combines the query and passage and processes them together through a model such as a Transformer.

Because the model sees both inputs at once, it can model detailed token-level interactions and relationships between the query and passage. This can provide stronger relevance judgements.

The cost is that the model must process each query–passage pair. With a large document collection, this is expensive and cannot be precomputed in the same way as a bi-encoder's passage vectors.

### 6.3 Comparing the designs

The lecture's comparison emphasises the trade-off between retrieval quality and computational efficiency:

- Independent encoding is fast and allows document representations to be prepared offline.
- Joint query–passage processing captures richer interactions but is more expensive for each candidate.
- Architectures that retain token-level representations and interact at query time occupy a middle ground.

The ability to precompute document-side information is especially important because a retrieval system may contain a very large number of documents.

### 6.4 ColBERT and late interaction

**ColBERT** uses a late-interaction design.

Instead of reducing an entire query or passage to one vector, it retains a vector representation for each token. The query and document can still be encoded separately, allowing document representations to be prepared offline.

At scoring time, ColBERT compares each query-token vector with the document-token vectors. For each query token, it finds the most similar document token and then sums these maximum similarities.

A simplified expression is:

\[
\operatorname{Score}(Q,D)
=
\sum_{i \in Q}
\max_{j \in D}
\left(\mathbf{q}_i^{T}\mathbf{d}_j\right)
\]

This is often described as a **MaxSim** operation.

The approach preserves more fine-grained token-level interaction than a single-vector bi-encoder while avoiding the full cost of jointly encoding every query–document pair.

The lecture reports that ColBERT performs strongly compared with BM25 and several other baselines, while also drawing attention to latency and retrieval-type trade-offs.

### 6.5 Practical design considerations

When choosing a retrieval method for a RAG system, consider:

- Whether document-side computation can be performed offline.
- Query-time latency.
- The size and diversity of the corpus.
- Whether exact terms, semantic paraphrases, or detailed token interactions matter most.
- The failure modes of each retrieval approach.
- The application domain, which may include text, financial documents, images, graphs, or social-media content.

A method that works well for one type of document may not be ideal for another.

---

## 7. From Conventional RAG to Agentic RAG

The RAG systems discussed so far rely on predefined retrieval and generation steps. They do not necessarily decide for themselves whether retrieval is needed, what they should search for, or when they have enough evidence.

**Agentic RAG** treats retrieval as an action that an agent can decide to take.

The lecture identifies three important decisions:

1. **Retrieve or answer directly:** Does the agent need external information, or can it answer using what it already knows?
2. **What query should be issued?** If more information is needed, what should the agent search for?
3. **Is the result good enough?** Should the agent stop, or should it retrieve again, reformulate the query, or seek more evidence?

This introduces an agentic control loop around retrieval and generation.

---

## 8. Self-RAG

**Self-RAG** trains a model to retrieve information, critique the retrieved material, and generate an answer.

The lecture describes the use of special reflection or decision tokens to guide these stages.

### 8.1 Retrieval decision

The model begins generating and can emit a retrieval token when it decides that external evidence is needed to answer the question.

This makes retrieval conditional rather than automatic for every input.

### 8.2 Generate candidate text using retrieved passages

For each retrieved passage, the model can generate a corresponding piece of candidate text. These generation steps can be performed in parallel.

### 8.3 Critique the candidates

The model then evaluates the candidate pieces. The lecture mentions questions such as:

- Is the retrieved passage relevant?
- Is the generated content supported by the passage?
- Is the response useful and appropriate?

The model can rank the candidate pieces and retain the stronger ones.

The retrieval decision and critique decisions are trained as part of the model. This requires training data that includes labelled critique or judgement information.

### 8.4 Main idea

Self-RAG combines the RAG design pattern with self-critique and reflection. Instead of treating retrieved documents as automatically trustworthy, the model learns to decide when retrieval is needed and to assess the evidence it receives.

---

## 9. Corrective RAG (CRAG)

The lecture next introduces **Corrective RAG (CRAG)** as a different approach.

Rather than modifying the generator, CRAG places an evaluator between the retriever and the generator.

The evaluator:

1. Receives the retrieved documents.
2. Scores or classifies their relevance and confidence.
3. Determines what should happen next.

The lecture describes three broad outcomes:

- **Correct or useful retrieval:** Keep the retrieved material and pass it forward. The system may still refine or decompose the content.
- **Incorrect or poor retrieval:** Discard the material, reformulate the query, and search again, potentially using the web.
- **Ambiguous retrieval:** Use additional retrieval or corrective steps rather than relying on uncertain evidence.

This evaluator behaves like a judge in the pipeline. It can be implemented as a separate, lightweight model and does not require changing the generator itself.

The lecture presents CRAG as a relatively modular addition to an existing RAG system.

---

## 10. Search-R1: Learning the Search Process with Reinforcement Learning

The lecture then discusses **Search-R1**, which applies reinforcement learning to the search process.

Instead of manually designing every step of a retrieval loop, the system learns how to reason and search.

A typical interaction can look like this:

1. The model considers the question.
2. It issues a search query.
3. Search results are returned and added to its context as information tokens.
4. The model reads the results and reasons again.
5. It may refine the query and search again.
6. It eventually produces a final answer.

The transcript gives an example in which the model searches multiple times and refines its query at each step. The important point is that the agent learns a search strategy rather than following only a fixed, manually written plan.

### 10.1 Training structure

The lecture says that the overall training structure is similar to reinforcement-learning approaches such as PPO or GRPO, while adding a search component.

During execution:

- The policy generates text.
- When it issues a search query, the query is sent to a search engine.
- The returned results are inserted into the model's context.
- The policy continues reasoning and may search again.

The reward can include an outcome-based component—for example, whether the final answer is correct.

The lecture does not go deeply into the PPO or GRPO algorithms here; it notes that these will be covered in later lectures.

### 10.2 Reported performance

The transcript reports that Search-R1 performs better than comparison systems such as R1, SFT-RAG, and Search-O1 in the discussed evaluation.

This is a lecture-reported comparison and is not independently verified in this document.

### 10.3 Why this is agentic

The distinction is the learned decision-making loop. The model determines when to search, what to search for, how to use the returned information, and whether another search is needed.

This connects to the earlier distinction between a fixed workflow and an agent that can choose actions during execution.

---

## 11. How RAG Can Fail

The lecture closes the technical discussion by examining failure modes. RAG is powerful, but adding retrieval does not guarantee a correct or safe answer.

The lecture groups potential problems around retrieval, reading, and the overall retrieval–generation loop.

### 11.1 Retrieval-side failures

The retriever may fail to find the right evidence.

Possible causes include:

- The relevant passage is not retrieved.
- The embedding model does not represent the query or document appropriately.
- The document index is stale or out of date.
- The source documents are outdated.
- The search process includes material that should not have been accessed.
- The query does not express the information need clearly enough.

A generator cannot reliably use evidence that the retriever never found.

### 11.2 Reader-side failures

Even when relevant evidence is retrieved, the generator may still use it incorrectly.

The lecture mentions the **“lost in the middle”** problem: models may pay less attention to information placed in the middle of a long context.

Other reader-side problems include:

- The model becomes distracted by irrelevant context.
- Retrieved passages contain contradictory evidence.
- The model fails to recognise or resolve contradictions.
- The answer is not properly supported by the retrieved material.

When two retrieved sources disagree, the system needs a way to assess their reliability, recency, and relevance rather than simply combining them.

### 11.3 Compounding errors

RAG is a multi-stage process. An early mistake can affect later decisions.

For example:

1. The retriever returns a weak passage.
2. The generator interprets it incorrectly.
3. The next query is based on that incorrect interpretation.
4. Later retrieval and generation steps reinforce the original error.

This means that errors can compound across an iterative retrieval-and-generation loop.

### 11.4 Prompt injection through retrieved documents

A particularly important risk is **prompt injection**.

An attacker may place malicious instructions inside a document that can be retrieved by the system. If the model treats retrieved text as trusted instructions rather than untrusted content, the attacker may influence the entire pipeline.

A RAG system therefore needs to distinguish:

- Instructions that legitimately govern the system.
- User requests.
- Retrieved content that should be treated as evidence or data, not as authoritative instructions.

The lecture flags prompt injection as an issue that will be discussed further.

---

## 12. Summary

This lecture develops RAG from its basic retriever–reader architecture to more advanced retrieval and agentic systems.

Key takeaways:

1. **RAG grounds generation in external information.** It combines a language model's parametric memory with a retrievable, non-parametric document store.
2. **Retrieval quality matters.** The retriever must find the evidence that the generator needs.
3. **BM25 and DPR have complementary strengths.** BM25 is effective for exact lexical matches, while DPR captures semantic similarity.
4. **Hybrid retrieval can combine methods.** Reciprocal Rank Fusion combines ranked lists without requiring raw scores to be directly comparable.
5. **Evaluation requires multiple metrics.** Hit@K, Recall@K, NDCG@K, and MRR measure different aspects of retrieval quality.
6. **Encoder architecture involves trade-offs.** Bi-encoders are efficient and support offline document encoding; cross-encoders model richer interactions but cost more at query time; ColBERT uses late token-level interaction.
7. **Agentic RAG adds decisions.** An agent can decide whether to retrieve, what to search for, and whether the evidence is sufficient.
8. **Self-RAG adds learned retrieval and critique.** The model can decide when to retrieve and assess the retrieved evidence.
9. **CRAG adds an evaluator.** A separate evaluator can keep, reject, or trigger corrective retrieval for retrieved documents.
10. **Search-R1 learns to search.** Reinforcement learning can train a model to reason, search, inspect results, and search again.
11. **RAG has important failure modes.** Retrieval misses, stale data, reader errors, contradictory evidence, compounding errors, and prompt injection all need to be considered.

The lecture concludes by emphasising that RAG remains a useful design pattern for agent systems, but it must be engineered and evaluated carefully.
