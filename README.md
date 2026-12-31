# Study Plan — Generative AI, LLMs, and RAG

**Version 1.5 | December 30, 2026 | Career Intelligence Assistant — CPU-first, R$ 0 additional budget, tests from Week 1, and flexible hosting**

## 1. Objectives

Complement Samuel Brísio's experience in Python, NLP, ML, model evaluation, and infrastructure with AI Engineering, Data Engineering/Analytics, and explainable recommendation systems. Build the **Career Intelligence Assistant**, a product designed exclusively for job candidates that transforms job postings and institutional statements into market intelligence, highlights technical skill gaps, compares cultural preferences explicitly stated by the user, and suggests development projects.

Users should be able to investigate the job market, understand the origin of the results, select priorities, and access recommendations that respect their learning budget. The platform does not select candidates, infer personality, or estimate the probability of being hired. Stated culture does not necessarily reflect the culture actually practiced.

By the end of the plan, the learner should be able to:

- Explain LLMs, prompting, tokenization, and inference; integrate models through APIs with contracts, validation, and limits.
- Build traceable ingestion pipelines, structured extraction, and a skills taxonomy; evaluate multilabel classification errors.
- Implement lexical and vector search, RAG with citations and abstention, SQL tools, and limited workflows/agents.
- Model relational data, calculate metrics with explicit denominators, evaluate biases, and visualize results.
- Implement transparent matching and recommend projects based on skill-gap coverage, effort, and evidence; compare against baselines, including direct LLM usage.
- Publish a testable, documented, and reproducible application.

**Professional motivation:** In the previous sample of 12 AI job postings analyzed on December 21, 2026, 9 mentioned LLMs/GenAI, 9 mentioned APIs, 6 mentioned agents, 5 mentioned SQL, and 3 mentioned RAG as key requirements. These are historical figures mentioned in version 1.1, not the result of a new audit of the spreadsheet. The sample is small and targeted at the user's profile; it is not representative of the job market. The expanded scope broadens the demonstration of skills without replacing dedicated study of Power BI or large-scale data engineering.

## 2. Skills This Plan Develops

This section evaluates how version 1.5 of the study plan contributes to Samuel's professional development, taking into account his academic experience, technical knowledge, and career goals.

Unlike previous versions, this assessment considers the full scope of the **Career Intelligence Assistant**, including AI Engineering, RAG, Data Engineering, Data Science, cultural analysis, recommendation systems, optimization, and deployment.

The assessment distinguishes between two aspects:

- **Planned development:** Skills that will be studied and applied throughout the modules in version 1.5.
- **Remaining gaps:** Areas that will not be covered in sufficient depth by the project and may require additional study or complementary projects.

The coverage indicated represents the plan's potential for skill development, not skills that have already been acquired. For a skill to be considered consolidated, it must be implemented, tested, and its technical decisions must be explainable independently.

### 2.1 Competency Matrix and Expected Development

**Priorities:** P0 = essential; P1 = after the Week 6 MVP works; P2 = nice to have, with no dedicated study time. The Week 1 extractor and basic logging stay in the plan even though their wider topics are P2.

| Competency | Coverage in v1.5 | Professional Impact | Priority |
|---|---|---|---|
| LLMs and Generative AI | API integration, prompting, inference, structured outputs, caching, and cost control | High | P0 |
| Embeddings and Information Retrieval | Embeddings, lexical and semantic search, pgvector, and hybrid search | High | P0 |
| RAG | Ingestion, retrieval, generation, citations, abstention, and evaluation pipelines | Very High | P0 |
| Agents and Tool Calling | LangGraph, SQL tools, workflows, execution control, and comparison with deterministic workflows | High | P0 |
| SQL and Relational Modeling | PostgreSQL, CTEs, window functions, constraints, indexes, and analytical queries | High | P0 |
| Data Engineering | ETL, snapshots, deduplication, idempotency, lineage, and data validation | Very High | P1 |
| NLP and Multilabel Classification | Structured extraction, skills taxonomy, normalization, and classifier evaluation | Very High | P2 |
| Exploratory Data Analysis and Data Science | Market analysis, skill frequency, co-occurrence, segmentation, and indicator interpretation | High | P1 |
| Analysis of Stated Organizational Culture | Value extraction, semantic classification, and comparison with user-stated preferences | High | P1 |
| Recommendation Systems | Content-based matching, scoring, weighting, explainability, and uncertainty analysis | Very High | P1 |
| Combinatorial Optimization | Project selection considering skill coverage, effort, budget, and prerequisites | High | P1 |
| Experimental Evaluation and Benchmarks | Comparison between RAG, conventional chatbots, and algorithmic recommendations; sensitivity analysis | Very High | P0 |
| Back-end Development | FastAPI, Pydantic, contracts, error handling, and service integration | High | P0 |
| Software Testing and Quality | Pytest and test-first development from Week 1, CI from Week 2, mocks, integration tests, and result validation | Very High | P0 |
| Visualization and BI | Streamlit, Plotly, interactive dashboards, filters, and market indicators | High | P2 |
| Security and Privacy | Data protection, session isolation, secrets management, prompt injection, and data minimization | High | P0 |
| Docker, CI/CD, and Deployment | Docker Compose, GitHub Actions, logs, and cloud deployment | High | P0 |
| Observability and MLOps | Structured logs, latency, API usage, caching, and operational monitoring | Medium | P2 |

### 2.2 Competencies That Will Remain Gaps

Version 1.5 does not aim to train specialists in every area related to the project. Some competencies will continue to require further development afterward.

| Competency | Coverage in v1.5 | Recommended Next Steps |
|---|---|---|
| Power BI | Not included | Independent BI project |
| React and TypeScript | Not required for the project | Improve the interface after consolidating the back end |
| Airflow and dbt | Only related data engineering concepts are covered | Pipeline orchestration project |
| Apache Spark | Out of scope | Study when distributed processing becomes necessary |
| Kubernetes in Production | Not included | Develop deeper expertise later |
| Advanced MLOps | Introductory coverage | Study model versioning, registries, and monitoring |
| Advanced Cloud | Lightweight VPS deployment | Develop deeper expertise in AWS, Azure, or GCP |
| Large-Scale Data Engineering | Small-scale batch pipeline and relational database | Develop a dedicated project involving scalable pipelines |

### 2.3 Expected Professional Outcome

Upon completing version 1.5, the goal is for Samuel to be able to demonstrate applied competencies across four major dimensions:

1. **AI Engineering:** Develop applications using LLMs, embeddings, RAG, constrained agents, APIs, and quality evaluation.
2. **Data Science and Analytics:** Structure data, investigate patterns, analyze professional requirements, and build interpretable indicators.
3. **Software and Data Engineering:** Implement pipelines, relational modeling, automated testing, service integration, and deployment.
4. **Research and Development:** Formulate hypotheses, establish baselines, conduct controlled experiments, interpret results, and document limitations.

The Career Intelligence Assistant should serve as practical evidence of these competencies, complementing previous academic experience at LBD and WiNet.

**Important limitation:** Completing the project does not mean achieving professional mastery of all these areas. The expected outcome is a portfolio demonstrating applied experience and learning ability, while clearly identifying the competencies that still require further development.

## 3. Schedule and Milestones

| Week | Focus | Reading/design | Practice/testing | Review/evaluation | Deliverable |
|---|---|---:|---:|---:|---|
| 1 | LLMs, APIs, structured extraction, pytest basics | 4 h | 8 h | 2 h | P1 — Job posting extractor |
| 2 | API integration, retrieval, embeddings, SQL, pgvector, basic CI | 3 h | 9 h | 2 h | P2 — Job search |
| 3 | RAG, FastAPI, citations, minimum deployment test | 3 h | 9 h | 2 h | P3 — First assistant |
| 4 | Evaluation, hybrid retrieval, and security | 3 h | 8 h | 3 h | P4 — Evaluation lab |
| 5 | SQL tools, agents, and LangGraph | 3 h | 9 h | 2 h | P5 — Hybrid querying |
| 6 | Integration, full CI, Docker, cloud deployment | 2 h | 8 h | 4 h | Job Intelligence MVP |
| 7 | ETL, analytical SQL, and dashboard | 3 h | 9 h | 2 h | P6 — Technical job market |
| 8 | NLP and stated culture | 3 h | 8 h | 3 h | P7 — Cultural intelligence |
| 9 | Matching, skill gaps, and recommendations | 3 h | 8 h | 3 h | P8 — Career optimizer |
| 10 | Final integration, benchmark, and publication/contingency | 2 h | 8 h | 4 h | Career Intelligence Assistant |
| **Total** | | **29 h** | **84 h** | **27 h** | **140 h** |

**Weekly routine (2 hours a day, 14 hours a week; job searching has its own separate time):**

- **Tests:** write them during practice hours, alongside each feature. They are not a separate phase.
- **Labeling:** Weeks 1, 2, 4, 7, and 8 need labeled data. An LLM drafts the labels, then Samuel reviews and corrects each one and logs the corrections. Reserve time for this within practice and review hours. Never use unreviewed LLM labels to measure quality.
- **Demo:** record a command-line or product clip of about one minute showing the week's new feature, plus a screenshot of the passing tests.

**Milestones:** Week 1: GitHub repository with the extractor; Week 3: first demonstrable RAG system; Week 6: job intelligence MVP with API, tools, and demo; Week 10: integrated portfolio prototype. Publish each milestone without waiting for the next one. If time runs short in Week 6, prioritize tested RAG over a sophisticated UI. In the final stage, reduce the corpus or the number of cultural dimensions, but do not omit evaluation, traceability, or methodological limitations.

The extended timeline is a proposal, not a mandatory calendar. Cloud deployment happens in Week 6. The following applies only if the VPS is chosen instead; its activities are included in the already-budgeted practice/testing and review hours: a 30–45-minute inventory in Week 1; a minimum local/remote test in Weeks 2–3 (up to 2 hours total, if access and availability allow); deployment and restart/recovery testing in Week 6; and a final verification in Week 10. If deployment exceeds the budget, use the fallback and reserve 1–2 contingency weeks; do not reduce scientific evaluation just to maintain the schedule.


## 4. Content, Readings, and Projects by Module

The URLs below were located or checked through web research on December 24, 2026 (the references from v1.1 have been preserved; new references were selected for the additional modules). Articles explain concepts; official documentation should be the primary reference for SDKs and interfaces, since older examples may not match current versions. Classic posts are retained only when the underlying concept is stable. Do not follow outdated installation instructions without first checking the documentation.

### Week 1 — LLM Fundamentals, Inference, and Integration

**Topics:** self-attention and causal masking; encoder-only (BERT), decoder-only (GPT), and encoder-decoder architectures; tokenization, input embeddings, logits and softmax, autoregressive generation; pre-training, instruction tuning, and alignment; context window and KV cache; quantization at a conceptual level; greedy decoding, temperature, top-k, and top-p; zero-shot/few-shot prompting, roles, and message formats; the difference between valid JSON and schema-compliant output; when to use prompting, RAG, or fine-tuning; HTTP, authentication, timeouts, 429/5xx responses, and validation errors; pytest basics (assertions, fixtures, parametrization, and mocks) and the test-first cycle.

**Guided readings (up to 4 hours):**

| Material | Type | What to Learn | Estimated Time | Time Spent | Completed |
|---|---|---|---|---|---|
| [The Illustrated Transformer — Jay Alammar](https://jalammar.github.io/illustrated-transformer/) | Conceptual blog post | Attention, encoder, and decoder; selective review | 25 min | 1 hour | :white_check_mark: |
| [The Illustrated GPT-2 — Jay Alammar](https://jalammar.github.io/illustrated-gpt2/) | Conceptual blog post | Decoder-only architecture, token-by-token generation, masking, and differences from BERT | 35 min | 1 hour | :white_check_mark: |
| [Illustrating RLHF — Hugging Face](https://huggingface.co/blog/rlhf) | Conceptual blog post | Pre-training, supervised fine-tuning, and alignment; no RLHF implementation required | 20 min | 40 min | :white_check_mark: |
| [Generation Strategies — Hugging Face](https://huggingface.co/docs/transformers/generation_strategies) | Conceptual guide/documentation | Greedy decoding and sampling; experiment with parameters without copying outdated examples | 25 min | | |
| [Introducing Structured Outputs — OpenAI](https://openai.com/index/introducing-structured-outputs-in-the-api/) | Technical post | JSON Schema, structured output, and the difference between syntax and semantics | 20 min | | |
| [Get Started — pytest](https://docs.pytest.org/en/stable/getting-started.html) | Official tutorial | Write and run a first test; one-time block before starting P1 | 45 min | | |

**P1 — Structured Job Posting Extractor**

- **Input:** 15–20 job postings or authorized excerpts, with human-reviewed labels (drafted by an LLM, then checked and corrected by hand) for company, job title, seniority, field, skills, work arrangement, and requirements. The output should be typed JSON using Pydantic: each requirement must include textual evidence, a canonical skill/original mention, and a classification of required, desirable, or not specified. Do not fill gaps with invented information. Include the source and date, a stable ID, and an explicit field for missing information.
- **Build order:** (1) write a failing test for the output schema; (2) make it pass with the Pydantic model; (3) run one real job posting end to end; (4) write tests for each error case, then handle it; (5) add the cache with its test; (6) expand to 5 postings, then 15–20.
- Implement an LLM adapter, CLI, cache, timeout handling, quota management, and schema error handling. Compare two prompts on a development subset and keep separate test examples.
- Measure the valid JSON/schema rate and accuracy for each field against the human-reviewed labels. Record the number of API calls and latency with and without caching.
- **Tests (written before the code they cover):** successful response, empty posting, unknown fields, invalid response, timeout, quota limit reached, and cache usage. Run a real smoke test with a small number of examples if the quota allows; clearly identify synthetic fixtures used in offline tests.
- **Deliverable:** An executable repository or folder containing a README, examples, schema, tests, and a results table. Publish it on GitHub by the end of the week.
- **Learning criterion:** Explain encoder versus decoder architectures, the effects of temperature/top-p, and the difference between valid output format and factual correctness. Implement an integration without relying exclusively on generated code. If the API is unavailable, complete the contract using a mock and explicitly document that real-world validation remains pending.

### Week 2 — Information Retrieval, Embeddings, and Vector Databases

**Topics:** consuming an external REST API (pagination, timeouts, retries, and rate limits); document preprocessing; chunking by size, overlap, and job-posting sections; IDs, offsets, versions, and metadata; TF-IDF/BM25, dense search, embeddings, cosine similarity, inner product, and normalization; exact versus approximate search; top-k, filters, and Precision@k, Recall@k, and MRR metrics; SQL persistence, parameterized queries, and vector indexes; running tests automatically with GitHub Actions.

**Readings (up to 3 hours):**

| Material | Type | What to Learn | Time |
|---|---|---|---:|
| [Semantic Search: Measuring Meaning — Pinecone](https://www.pinecone.io/learn/semantic-search/) | Technical blog post | TF-IDF, BM25, sparse and dense retrieval | 35 min |
| [Chunking Strategies for LLM Applications — Pinecone](https://www.pinecone.io/learn/chunking-strategies/) | Technical blog post | Chunk size, overlap, and structured chunking | 25 min |
| [Retrieve & Re-Rank — Sentence Transformers](https://sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html) | Conceptual guide | Bi-encoders, cross-encoders, and retrieval trade-offs | 20 min |
| [pgvector — Official README](https://github.com/pgvector/pgvector) | Practical reference | Vector types, cosine distance, filters, and indexes | 30 min |
| [Building and Testing Python — GitHub Actions](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) | Technical reference | CI with pytest, without keys or external calls | 25 min |

Remaining time: select a lightweight embedding model based on its license, language support, and memory requirements; study the SQL schema and design the experiment. For implementation, use [Sentence Transformers Quickstart](https://www.sbert.net/docs/quickstart.html).

**P2 — Semantic Job Search Engine**

- **API integration:** collect postings from one public jobs API (for example, a company board on Greenhouse, Lever, or Ashby) after checking its terms. Handle pagination, timeouts, and limited retries, and keep the collector behind a small interface so another source can be added later. Tests use saved or synthetic responses, never live calls.
- **Initial corpus:** approximately 20–40 authorized or synthetic job postings/statements, identified by source, URL, date, snapshot, section, and offsets. Verify redistribution permissions before publishing.
- Implement a lexical baseline (FTS5/BM25 or TF-IDF), lightweight CPU embeddings, and exact NumPy similarity. Use one chunking strategy, splitting by job-posting section. Persist results to avoid recomputation.
- **Mandatory vector database lab:** store embeddings in local PostgreSQL + pgvector, perform cosine top-k search and metadata filtering, and compare the results against NumPy for a small number of queries. Use local Docker if convenient. ANN at scale is not required.
- Define at least 20 development questions and reserve final test questions before tuning. Label sources/sections and evidence spans, not only chunk IDs, so a second chunking strategy can be compared fairly in Week 4.
- Create an indexing and querying CLI; return top-k results with source, section, score, and IDs. No LLM generator.
- **Tests:** chunk sizes, overlap, and offsets; stable IDs; metadata filters; top-k order on a tiny fixture with known answers; Recall@k and MRR checked against hand-calculated examples; repeated indexing does not create duplicates.
- **Basic CI:** run the Week 1 and Week 2 tests on every push, without API keys or external calls.
- Compare Recall@k, MRR, Precision@k (if annotations allow), indexing time, and query time. Separate questions for which no evidence is available.
- **Learning criterion:** Explain why lexical and semantic search retrieve different results; reproduce a vector query and an SQL query; demonstrate results from both methods using concrete questions.

### Week 3 — Basic RAG, API, and API Testing

**Topics:** the difference between parametric and external knowledge; offline ingestion/indexing, online retrieval, context assembly, token budgets, and generation; traceable citations, abstention, and limitations; REST contracts, Pydantic, FastAPI, and extending the existing pytest suite to the API with TestClient.

**Readings (up to 3 hours):**

| Material | Type | What to Learn | Time |
|---|---|---|---:|
| [Retrieval-Augmented Generation — Pinecone](https://www.pinecone.io/learn/retrieval-augmented-generation/) | Conceptual guide | Complete RAG workflow and use cases | 30 min |
| [Contextual Retrieval — Anthropic](https://www.anthropic.com/research/contextual-retrieval) | Engineering post | How context and retrieval influence quality; read the introduction and methodology | 30 min |
| [FastAPI — Testing](https://fastapi.tiangolo.com/pt/tutorial/testing/) | Practical reference | TestClient and its use with pytest | 25 min |

Remaining time: design the API, schema, abstention flow, and tests. Use [Pydantic — Models](https://pydantic.dev/docs/validation/latest/concepts/models/) to validate objects and the selected SDK's documentation for requests.

**P3 — Minimal, Auditable RAG API**

- Reuse P2. Keep ingestion separate from the server; the index must contain only permitted documents. A query retrieves top-k results, limits the context, calls the LLM, and validates the response.
- **Endpoints:** GET /health and POST /ask; the response includes text, status (answered/no evidence/error), citations by passage ID, and URLs/sections resolved by the server. Do not accept links invented by the model.
- Abstain when no sufficient evidence is retrieved; distinguish external failures from missing information. Adjust the rule using the development set.
- Keep a baseline without RAG for the Week 4 experiments. Pin the version, parameters, and corpus snapshot.
- Test using mocks: invalid request, empty retrieval, fabricated citations, timeout, and error/quota exceeded. Test integration between the real index and local API. Run a smoke test with a real provider if available.
- **Minimal interface:** an HTML page or Gradio, or Swagger/README for the first milestone; avoid spending the week on React.
- **Learning criterion:** Explain and demonstrate the complete query process, source provenance, and behavior when evidence is unavailable. Deliver the first RAG demo (a working link is preferred; a video/local alternative with examples is acceptable).

### Week 4 — RAG Evaluation, Optimization, and Security

**Topics:** retrieval versus generation evaluation; faithfulness, correctness, relevance, evidence coverage, abstention, and citation quality; baselines; hybrid search with Reciprocal Rank Fusion (RRF); conceptual reranking; indirect prompt injection, retrieved data as untrusted content, output validation, and access policies.

**Readings (up to 3 hours):**

| Material | Type | What to Learn | Time |
|---|---|---|---:|
| [Contextual Retrieval — Anthropic](https://www.anthropic.com/research/contextual-retrieval) | Engineering post | Experiments, contextual retrieval, and the effect of combining methods | 30 min |
| [Hybrid Search Overview — Pinecone](https://docs.pinecone.io/guides/search/hybrid-search) | Conceptual guide | Combining signals and RRF; the Pinecone service is not required | 25 min |
| [Faithfulness — Ragas](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/) | Metric reference | Break down claims and verify their support in the context | 20 min |
| [How to Evaluate a RAG Pipeline — MLflow](https://www.mlflow.org/articles/catch-regressions-early-with-rag-evaluation-and-mlflow-for-engineers/) | Technical blog post | Relevance, groundedness, and regression testing | 25 min |
| [LLM Prompt Injection Prevention — OWASP](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html) | Security guide | Indirect injection, isolation, validation, and least privilege | 30 min |

Remaining time: specify the evaluation protocol and rubric. Optional academic reading: [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217), an evaluation method rather than a course.

**P4 — RAG Evaluation Lab**

- Compare baseline A (LLM without RAG), B (RAG with lexical search), C (RAG with dense search), and D (hybrid RAG with RRF). It is mandatory to implement and evaluate **B or C as a baseline, plus D**, and include A on a small subset if the quota allows. P2 already provides isolated results for lexical/dense search. Completing all four full generative evaluations is optional, depending on quota.
- Optional, if time allows: compare section-based chunking with a second strategy.
- Use the same model, configuration, corpus, questions, and context budget for each comparable condition. Record parameters and changes; measure cold and warm cache separately.
- Minimum final set of 30 questions; target 40 (20 development + 20 held-out test, with answerable and unanswerable questions in each group). If only 30 are available, use 15 + 15. Do not reuse final test questions to tune prompts; freeze the set before tuning experiments.
- Annotate the expected answer, evidence by source/span, answerability label, question type, and reason for abstention. Security cases should also be kept in a separate set.
- Use rubric-based human evaluation as a low-cost reference. If using LLM-as-judge, validate agreement on a manually evaluated sample and document limitations; do not confuse automated judgment with ground truth.
- **Tests:** RRF on a small hand-calculated ranking; metric functions, including empty and unanswerable cases; development and test questions never overlap; malicious instructions in a fixture do not change permitted behavior.
- **Deliverable:** evaluation script, results in CSV/JSON, comparison report, simple ablations, and error examples.
- **Learning criterion:** Explain the difference between retrieval quality and answer quality, identify at least three real errors, and justify an improvement. The improvement is not required to outperform the baseline; a negative result is valid when properly analyzed.

#### Metrics Protocol

| Dimension | Measures | Interpretation |
|---|---|---|
| Retrieval | Precision@k, Recall@k, MRR (for answerable questions) | Relevant evidence retrieved and its ranking position |
| Generation | Correctness, relevance, and faithfulness to context | Compare the answer with the reference and verify every claim against the evidence |
| Citations | Structural validity and claim support | An ID existing in the context does not guarantee that the source supports the answer |
| Abstention | Correct abstention rate for unanswerable questions and false abstention rate for answerable questions | Avoid both fabrication and refusal to answer answerable questions |
| Security | Failure rate on adversarial cases, with examples | Do not claim absolute protection or infer security from a small number of tests |
| Operations | p50/p95 latency or raw values if the sample is small; tokens/calls; cache hit rate | Record sample size, hardware, errors, and observed/estimated cost |

Simple human rubric: correctness 0/1/2 (incorrect/partial/correct); relevance 0/1 (does not answer/answers); faithfulness = supported claims / verifiable claims. For abstention responses, use specific correctness metrics; do not automatically score text without claims as 100% faithful. Define criteria before measuring. Report denominators, averages, and examples; do not claim statistical significance with a small sample.

### Week 5 — Agents, Tool Calling, and Product Integration

**Topics:** tools and schemas, function/tool calling, execution by the application, state, routing, step/token/time limits, error handling, the difference between a fixed workflow and an agent that selects tools, introduction to LangGraph (nodes, edges, state), least privilege, exact SQL queries versus RAG responses.

**Readings (up to 3 hours):**

| Material | Type | What to Learn | Time |
|---|---|---|---:|
| [Building Effective Agents — Anthropic](https://www.anthropic.com/research/building-effective-agents?hsLang=en) | Engineering post | Workflows, agents, tools, and when not to use agents | 40 min |
| [LangGraph Overview](https://docs.langchain.com/oss/python/langgraph/overview) | Conceptual reference | State, nodes, edges, and explicit control | 25 min |
| [LangGraph — Graph API Checklist](https://docs.langchain.com/oss/python/langgraph/use-graph-api) | Practical reference | Implementing a minimal graph and control flow | 30 min |

The Anthropic post is from 2024: use its architectural patterns, not outdated SDKs. Read the selected provider's tool-calling documentation when implementing; use the remaining time for contracts and diagrams.

**P5 — Mini Job Intelligence Agent**

- First, implement a deterministic workflow that distinguishes structured queries from semantic search. Then implement a variation that allows the LLM to select a tool from an allowlist.
- Only two read-only tools: retrieve passages and count/list unique job postings by field, seniority, or skill using validated filters and parameters. Exact counts must not use retrieval top-k. The application executes the tools; the LLM must not receive arbitrary SQL, shell, file, or network access.
- Use a minimal LangGraph graph (state, tool selection, execution, return, or stop), or an equivalent Python workflow to validate the logic before building the graph. Basic hands-on LangGraph experience is mandatory; a complex autonomous agent is not required.
- Enforce an initial limit of up to 2 tool calls per query, a total timeout, argument validation, access restrictions, and fallback to the simple workflow. Never authorize write operations.
- Compare the workflow and agent using 8–10 development questions: selected tool, correct result, number of calls, latency, and errors. Test unknown tools, invalid arguments, and execution limits.
- Integrate only one useful tool into the final MVP; if the agent does not improve the solution, keep the workflow as the default and demonstrate the agent in experimental mode.
- **Learning criterion:** Be able to explain what characterizes an agent, how tool calling works, and why a deterministic solution may be preferable.

### Week 6 — MVP Integration, Evaluation, CI, and Publication

**Topics:** pinned versions and dependencies, Docker, extending the Week 2 CI with integration tests and the Docker build, structured logs, separation of configuration/secrets, documentation of trade-offs, basic cloud deployment (container, environment variables, secrets, and logs), held-out evaluation, free-tier limits, and maintenance.

**Readings (up to 2 hours):**

| Material | Type | What to Learn | Time |
|---|---|---|---:|
| [Dockerfile Overview — Docker](https://docs.docker.com/build/concepts/dockerfile) | Technical reference | Packaging, reproducibility, and execution; review only what is necessary | 20 min |
| [Deploy for Free — Render](https://render.com/docs/free) | Operational reference | Limits, inactivity suspension, and ephemeral storage | 20 min |
| [Spaces Overview — Hugging Face](https://huggingface.co/docs/hub/spaces-overview) | Operational reference | Distinguish compute billing, Spaces creation, and static pages | 15 min |
| [Creating a GitHub Pages Site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) | Operational reference | Static publication of documentation and results, not a Python backend | 15 min |
| [KV Cache Quantization — Hugging Face](https://huggingface.co/blog/kv-cache-quantization) | Optional technical blog post | Why attention caching and quantization affect memory usage and latency | 15 min |

Remaining time: delivery checklist. Prioritize reproducible execution and evaluation before trying a new hosting provider. For the VPS, selectively read [Compose in Production](https://docs.docker.com/compose/how-tos/production/) and [Docker Resource Constraints](https://docs.docker.com/engine/containers/resource_constraints/) during the practice block; Render/Spaces/Pages above are fallback references, not mandatory tasks.

**Technical MVP Delivery:** Consolidate P1–P5, run the RAG held-out evaluation once after freezing the configuration, execute automated tests and a real smoke test using the available quota, document performance, package, publish, and verify access. The next stage expands the same product with market intelligence, culture, and recommendations. Reserve an additional held-out set for final integration, without tuning against results already used.

**Cloud deployment:** deploy the app container to one major provider (AWS, Google Cloud, or Azure) so recruiters can open a live demo. Before creating an account, check the current free tier, whether it requires a credit card, and how to set a spending alert. If a card is not acceptable or the free tier does not fit, use the HostGator VPS or another option in Section 6.2. This replaces the VPS work rather than adding to it.

**Learning criterion:** Explain the architecture, show logs/tests, reproduce execution in a clean environment, discuss limitations, demonstrate one query and one abstention, and interpret the results.

### Week 7 — Job Market Data Engineering and Analytics

**Topics:** normalized relational modeling, keys/constraints, joins and cardinality, CTEs, GROUP BY, window functions, indexes, and EXPLAIN; batch ETL, validation and quarantine, idempotency, deduplication, snapshots, and lineage; entities and skills taxonomy, group analysis, co-occurrence, denominators, and missing data.

| Material | Type | What to Learn | Time |
|---|---|---|---:|
| [Window Functions — PostgreSQL](https://www.postgresql.org/docs/18/tutorial-window.html) | Official tutorial | Ranking, partitions, and time series | 25 min |
| [Merge, Join, Concatenate and Compare — pandas](https://pandas.pydata.org/docs/user_guide/merging.html) | Technical guide | Cardinality and join validation | 25 min |
| [Skills & Competences — ESCO](https://esco.ec.europa.eu/en/classification/skill_main) | Taxonomy reference | Canonical skills and synonyms; a reference, not a measure of the Brazilian market | 25 min |
| [Plotly Python](https://plotly.com/python/) | Visualization examples | Bar charts, heatmaps, and filters | 20 min |

Remaining time: define the relational model, quality rules, and denominators. Implement queries in the selected PostgreSQL environment, parameterizing values and selecting filters/keys through an allowlist.

**P6 — Technical Market Intelligence Lab**

- Import an authorized CSV/export, map columns, and maintain an immutable raw record (or a reference/hash when reproduction is not permitted). Identify duplicate job postings using external ID, canonical URL, and supporting signals (company/title/location/text); review possible collisions. Separate unique job postings, versions, and observations.
- Create tables for companies, job postings, sources/snapshots, skills, aliases, and job_skill, preserving the original mention, requirement class, and evidence. Normalize Python/Python3, AWS/Amazon Web Services, etc., without arbitrarily merging distinct skills. Start with a small dictionary of 30–50 skills; review unknown cases.
- Reuse P1; classify explicit mentions as required, desirable, or not specified; unverified inferences must be kept separate. Manually annotate 20–30 postings distributed across fields, separating development/test data by posting (and by company whenever possible). Measure precision, recall, micro/macro F1 by skill and requirement class, support, and normalization errors.
- Calculate the proportion of unique job postings containing each skill, using eligible postings in the selected filter as the denominator; display N, date, and completeness. Avoid double-counting within a posting and show requirement classes separately; flag conflicts. Display demand by field/seniority, skill pairs (joint count and support; optional lift with minimum support), and trends only if comparable time snapshots are available.
- Implement a Streamlit/Plotly dashboard or equivalent, with filters and charts for frequency, co-occurrence, and unknown data; update it using the same SQL query as the API. Distinguish observed frequency from actual market demand.
- **Tests:** repeated imports do not multiply records; joins do not change expected counts; aliases are correct; missing fields do not become zero; duplicates across sources; invalid-record quarantine; queries compared against manual calculations using fixtures.
- **Deliverable:** reproducible ingestion and analysis scripts, SQL schema, dictionary, mini-dashboard, and quality report. Criterion: explain the origin and denominator of every indicator.

### Week 8 — NLP Applied to Stated Organizational Culture

**Topics:** content analysis, multilabel taxonomy, evidence, negation and ambiguity, comparisons between sources and groups, annotation agreement, selection and disclosure biases.

| Material | Type | What to Learn | Time |
|---|---|---|---:|
| [Metrics and Scoring — scikit-learn](https://scikit-learn.org/stable/modules/model_evaluation.html) | Conceptual guide | Multilabel metrics, micro/macro, and support | 30 min |
| [Common Pitfalls — scikit-learn](https://scikit-learn.org/stable/common_pitfalls.html) | Conceptual guide | Leakage, splits, and validation | 25 min |
| [Introducing Structured Outputs — OpenAI](https://openai.com/index/introducing-structured-outputs-in-the-api/) | Post review | Contracts for extracting dimensions, stance, and evidence | 15 min |
| [Contextual Retrieval — Anthropic](https://www.anthropic.com/research/contextual-retrieval) | Technical review | Preserving the context that supports a claim | 20 min |

Remaining time: build a codebook with positive, negative, ambiguous, and absent examples. There is no universal taxonomy of corporate culture; the initial proposal is exploratory.

**P7 — Stated Cultural Intelligence Lab**

- Initial selectable dimensions: autonomy, collaboration, learning/development, innovation, flexibility, social impact, and results orientation. Distinguish a mention of a value from an explicit policy (for example, remote work), without inferring one from the other.
- Use authorized job postings and institutional company pages, recording the source, type, company, date, and permitted literal excerpt or verifiable reference. Do not extrapolate from a single job posting to the entire organization.
- Compare a dictionary baseline and structured LLM on an annotated sample of 20–30 excerpts, including ambiguous/negated examples and splits by company whenever possible. Each output must include dimension, stated stance (favorable, restrictive, ambiguous, or not mentioned), evidence, and review status; absence means unknown. Human review is mandatory during evaluation.
- Measure multilabel F1, evidence precision, and errors by dimension. With a second volunteer annotator, measure agreement before resolving disagreements; if there is only one annotator, state this limitation.
- Show prevalence by source: proportion of companies with a mention on an institutional page and proportion of job postings with a mention in the posting; never combine different denominators. Analyze differences in emphasis by field, sector, and job title for groups with sufficient support; record co-occurrence and N. Do not treat a difference as a contradiction or claim that it reflects actual practice.
- **Tests:** negated and ambiguous excerpts; absence remains unknown; job-posting and institutional-page denominators stay separate.
- **Deliverable:** documented taxonomy, evaluated extractor, comparative visualizations, evidence, and limitations. No psychological profiles, sensitive inferences, or scoring for employer candidate selection.

### Week 9 — Matching and Development Recommendations

**Topics:** content-based recommendation; candidate generation, scoring, and ranking; weights, normalization, coverage, and uncertainty; weighted maximum coverage under a budget (greedy algorithm and exact enumeration for small instances), prerequisites, and sensitivity analysis.

| Material | Type | What to Learn | Time |
|---|---|---|---:|
| [Recommendation Systems Overview — Google Developers](https://developers.google.com/machine-learning/recommendation/overview/types) | Conceptual guide | Candidate generation, scoring, and reranking | 30 min |
| [CP-SAT Solver — OR-Tools](https://developers.google.com/optimization/cp/cp_solver/) | Optional technical guide | Modeling variables and constraints; not required for the initial algorithm | 30 min |
| [Metrics and Scoring — scikit-learn](https://scikit-learn.org/stable/modules/model_evaluation.html) | Guided review | Interpreting metrics and evaluation limitations | 15 min |

Remaining time: write formulas, manual examples, and acceptance criteria before implementation.

**P8 — Matching Engine and Project Optimizer**

- Candidate-provided profile: skills with evidence-based levels (self-reported, project-based, or professional experience), goals, hours, constraints, and areas of interest. An unknown profile value does not mean a lack of skill; cultural preferences are explicit choices, not personality tests.
- **Technical matching:** explicitly initialized weights (e.g., required = 2, desirable = 1, unclassified kept separate); show observed coverage and an interval accounting for unknown information. **Cultural matching:** only selected dimensions, evidence by source, and a distinction between explicit divergence and missing evidence. Display results separately; never produce an employability score. Allow weight adjustments; record sensitivity and the weights used in each result.
- Example score by dimension: S = sum of satisfied weights / sum of evaluable weights; coverage = evaluable weight / total applicable weight. Possible compatibility interval = [satisfied weight / total weight, (satisfied weight + unknown weight) / total weight]. If the total or evaluable weight is zero, show that the score cannot be calculated when appropriate. Satisfaction may be binary in the MVP. Do not turn this range into a statistical interval or probability.
- **Skill gaps:** target skills derived from filtered job postings, transparent weighting of required/desirable frequency, explicitly stated required level, current level (or need for verification), and estimated effort in hours. Do not confuse absence from a résumé with a confirmed skill gap; the user must confirm it.
- Initial catalog (10–20 plannable projects) with demonstrated skills, deliverables, estimated hours, dependencies, cost, and sources. The LLM may propose candidates or describe scope using RAG, but they only enter the ranking after field and evidence validation.
- **Optimizer:** maximize the sum of weights of distinct skills covered by a set of projects, subject to hours, budget, and prerequisite constraints. Use greedy selection by marginal gain/hours; compare with exact enumeration on small instances (or optional OR-Tools). Avoid counting the same skill twice, infeasible solutions, and recommendations with missing prerequisites. Show alternatives, why each project was selected, incremental coverage, and adjustable effort estimates.
- Test with fictional profiles: missing information, desirable versus required requirements, extreme weights, insufficient cost/time, redundant skills, prerequisites, and no feasible project. Measure feasibility, weighted coverage, difference from the optimum on small instances, and ranking changes under alternative weights/hours.
- **Deliverable:** tested deterministic engine, technical/cultural comparison page, and recommendations with evidence, criteria, costs, and limitations. No collaborative filtering or prediction of professional success.

### Week 10 — Integration, Benchmark, and Final Demo

**Topics:** end-to-end tests with fixtures, paired benchmarks, validation of indicators and recommendations, presentation, and deployment limitations. Reuse the Docker, GitHub Actions, and RAG documentation from Weeks 4 and 6. For the interface, consult [Streamlit Caching](https://docs.streamlit.io/develop/concepts/architecture/caching) and separate public caching from private session state.

- Freeze the corpus/snapshots, taxonomies, rules, prompts, model, and configuration before evaluation. Preserve the Week 4 RAG test and separate new final tests (do not tune against their results). Select approximately 12 decision and query scenarios, including quantitative, cultural, matching, and recommendation questions; use independent manual references.
- Compare A: direct LLM without a corpus; B: the same LLM with relevant data/evidence provided in the prompt (use the same budget when feasible and declare differences); C: RAG + SQL + rules/optimization platform. Record conditions, evidence, errors, and inconclusive results. A vs. C shows the effect of data access and architecture; B vs. C helps isolate additional value. If the API is unavailable, present the deterministic benchmark and mark generative evaluation as pending; never use a mock as proof of quality.
- Measure exact counts, correctness and traceability, weighted coverage, budget compliance, diversity when relevant, latency/calls/estimated cost, explanations, and abstention cases. Use a predefined evaluation rubric without claiming universal superiority.
- Perform end-to-end tests, session-boundary tests, indirect injection tests, duplicate tests, and personal-data tests; keep structured logs free of sensitive content. Run CI build/tests in a clean environment.
- Publish a README in English, architecture, authorized/synthetic demonstration data, benchmark report, limitations, Docker commands, and a video or verified demo URL. If no viable free hosting is available, publish a labeled static demo and a video showing a real local execution.
- **Deliverable:** the integrated product and experimental report are the final project. Do not start another project from scratch.

## 5. Final Project — Career Intelligence Assistant

### Problem and Value Proposition

Candidates need to make decisions based on real job postings, understand the skills being demanded, identify skill gaps, find companies aligned with their own preferences, and plan their learning investments. A general-purpose chatbot can suggest ideas, but this application must provide versioned data, auditable counts, reproducible filters, and recommendations that respect constraints. The benchmark tests this added value rather than assuming it exists.

### Motivation — Why Build This Platform?

Job searching and career planning involve making decisions with incomplete information. Job postings are scattered across different sources, use different names for similar skills, and do not always distinguish mandatory requirements from desirable qualifications. Candidates repeatedly need to compare postings, assess their own preparedness, and decide where to invest their time. In data and AI, rapidly changing tools make it especially important to understand what is required **in the observed sample**, rather than relying exclusively on generic lists of technologies or trends.

The project arises from three concrete needs: (1) identifying which skills to develop to improve alignment with areas of interest; (2) selecting jobs and companies based on both technical knowledge and personal preferences; and (3) directing study time toward portfolio projects that demonstrate relevant and complementary skills, supported by traceable evidence.

There is also a data science motivation: investigating how companies **state** their values, practices, and expectations in job postings and on institutional pages, regardless of whether the candidate wants to use this information in their job search. The object of analysis is documented discourse, not employees' actual behavior. The absence of a mention does not mean the absence of a value, and differences between sources are hypotheses about differences in emphasis, not evidence of contradictions or actual organizational culture.

The product hypothesis is that combining structured data, statistical analysis, semantic search, matching rules, and optimization can provide more reproducible, explainable, and decision-useful answers than a generic LLM query. This benefit is not assumed: it must be tested against the baselines defined in Week 10, including a chatbot given comparable relevant data.

### Questions We Aim to Answer

| ID | Research or Product Question | How to Answer and Verify |
|---|---|---|
| Q01 | Which technical skills appear most frequently in job postings from the selected fields and seniority levels? | Frequencies across unique job postings, N, time window, source, and coverage. |
| Q02 | Which skills are explicitly classified as required, desirable, or not specified? | Structured extraction with supporting evidence excerpts and manual validation; keep categories separate. |
| Q03 | How do the skill profiles demanded by AI, Data Science, Data Analytics, BI, Data Engineering, and MLOps differ? | Compare proportions by group; show the size and composition of each sample. |
| Q04 | Which skills tend to appear together? Which combinations could guide portfolio projects? | Co-occurrence across unique job postings, support, and denominators; do not infer causality. |
| Q05 | Do job requirements change over time or according to work arrangement, field, or seniority? | Comparable filters and snapshots; perform temporal analysis only when sufficient coverage is available. |
| Q06 | What values and workplace characteristics do companies state in job postings and on institutional pages? | Multilabel classification, evidence, and prevalence by source type. |
| Q07 | How do stated cultural emphases vary across industries, roles, and companies? Are there values that appear together or are emphasized differently across the two sources? | Exploratory comparisons, N per group, and co-occurrence; do not infer actual practices or contradictions from differences. |
| Q08 | Which jobs align with the skills reported by the candidate? Which requirements are still unmet or unknown? | Technical matching with transparent weights, evidence, and coverage, without estimating hiring probability. |
| Q09 | Which companies or job postings contain statements compatible with the preferences selected by the candidate? Where is information missing? | Cultural matching independent of technical matching, by dimension and source, with unknown information explicitly identified. Do not assess personality or use this for candidate screening. |
| Q10 | Which learning gaps should be prioritized based on observed relevance, career goals, and effort? | Weighted matrix, confirmed versus unknown gaps, adjustable weights, and sensitivity analysis. |
| Q11 | Which individual projects or combinations of projects cover the greatest number of distinct skills within a time and cost budget while respecting prerequisites? | Catalog, weighted coverage, optimization, explanation, and comparison against a baseline. |
| Q12 | How can each indicator, match, and recommendation be justified using the available sources? | Reproducible SQL queries, verified RAG citations, snapshots, rules, and abstention when evidence is missing. |
| Q13 | In which tasks does the platform provide added value compared with a direct chatbot, including when the chatbot receives similar data? | Paired benchmark of counts, evidence, correctness, coverage, feasibility, latency/cost, and limitations. |

Questions Q01–Q07 form the exploratory market research dimension; Q08–Q12 form the personalized decision-support dimension; and Q13 is the product evaluation dimension. Do not use a small convenience sample to generalize to the entire job market or present results as findings before the analysis has been conducted.

### Use Cases — The Candidate's Perspective

**Primary actor:** A candidate interested in technology/data who wants to understand opportunities, identify companies compatible with their preferences, and plan professional development. The same user can explore the database without creating a profile.

**Secondary actor:** A researcher/analyst exploring the job market and stated cultural discourse in aggregate. No workflow is intended for recruiters to evaluate candidates.

| Use Case | Scenario and Main Flow | Expected Outcome | Questions |
|---|---|---|---|
| UC01 — Explore Market Intelligence | The user selects a field (e.g., AI), junior seniority, work arrangement, and time period; then explores skills, desirable qualifications, and recurring skill pairs. | Dashboard with counts/proportions, N, filters, sources, distinction between required/desirable skills, and coverage warnings. | Q01–Q05 |
| UC02 — Compare Career Paths | The user compares AI Engineering with Data Science and/or BI to identify shared and specific skills. | Comparison of requirement profiles, with separate criteria and samples. | Q01–Q05 |
| UC03 — Investigate Stated Culture | The user or analyst selects companies/industries and compares values mentioned in job postings and institutional pages. | Distribution by dimension and source type, supporting excerpts, unknown/missing information, and interpretive limitations. | Q06–Q07 |
| UC04 — Configure Professional Profile | The candidate records skills, proficiency levels, and evidence they wish to share; then defines their field, seniority, work arrangement preferences, and study time. | Editable session profile; unknown fields are kept separate from skills the candidate has not mastered. The public demo uses fictional profiles. | Q08–Q11 |
| UC05 — Find Technically Compatible Jobs | The candidate selects one or more job postings and compares them with their profile, adjusting the importance of required and desirable skills. | Explained technical compatibility, fulfilled, pending, or unknown requirements, and links to sources. This is not a prediction of hiring success. | Q08, Q10, Q12 |
| UC06 — Find Statements Aligned with Preferences | The candidate selects autonomy, learning, collaboration, or other dimensions of interest and examines evidence from companies/job postings. | Compatibility with stated values by dimension and source, separate from the technical score; explicit divergence is distinguished from missing evidence. | Q09, Q12 |
| UC07 — Prioritize Career Gaps | The candidate chooses a career goal and reviews the skills they still need to develop, considering frequency and effort. | Adjustable prioritized skill-gap matrix with evidence of demand, effort estimates, and insufficient-information indicators. | Q08, Q10 |
| UC08 — Recommend a Project Plan | The candidate specifies, for example, 60 hours and a zero budget, then selects priority skills. The system validates candidate projects and selects a feasible combination. | Projects with scope, deliverables, covered skills, incremental gains, hours, dependencies, justifications, and alternatives. If no combination is feasible, the system communicates this and suggests adjusting the constraints. | Q10–Q12 |
| UC09 — Consult the Conversational Assistant | The user asks a natural-language question, for example: "Which RAG requirements appear in the job postings I selected, and how does my profile compare?" | Answer with SQL-based counts when necessary, passages retrieved through RAG, evidence, filters, and abstention when data is missing. | Q01–Q12 |
| UC10 — Audit a Result | The user selects a count, classification, or recommendation and asks where it came from. | Criteria, data version, evidence, weights, denominator, or algorithm components, depending on the result. | Q12 |
| UC11 — Evaluate the Application's Added Value | The developer uses predefined scenarios to compare a direct chatbot, a chatbot with context, and the platform. | Reproducible report, limitations, errors, and positive or negative results, without claiming universal superiority. | Q13 |

**Illustrative integrated workflow:** select a junior AI career goal → explore required and desirable requirements → enter demonstrable skills → select cultural preferences → compare job postings/statements → review skill gaps → specify an hours constraint → receive a set of projects and explanations → consult the sources. These examples are usage scenarios, not results that have already been measured.

**Delivery scope:** UC01, UC09, and UC10, in a basic query-and-evidence version, constitute the Week 6 MVP; UC01 and UC02 are expanded in Week 7 through SQL analysis and a dashboard; UC03 and the cultural component of UC06 are developed in Week 8; UC04–UC08 (including cultural matching) are integrated in Week 9. UC09 and UC10 are expanded with tools specific to the new modules, and UC11 is part of the Week 10 evaluation. The modules evolve according to the existing schedule, without introducing cultural or optimization features into the first MVP prematurely.

### Prototype Features

| Module | Candidate's Question | Implementation |
|---|---|---|
| Technical Market | Which skills appear in junior AI job postings? Which are mandatory? | Validated LLM extraction, taxonomy and SQL, proportions, co-occurrence, and filters |
| Stated Cultural Market | Which values do companies mention on their websites and in job postings? | Multilabel classification, evidence, and comparisons using separate denominators |
| Career Matching | Given my skills and preferences, where is there compatibility or missing information? | Separate technical and cultural scores, weights, coverage, and evidence |
| Career Development Optimizer | With 60 hours available, which projects cover the most skill gaps feasibly? | Gap analysis, catalog, ranking, and maximum coverage under constraints |
| Conversational Intelligence | Why were these projects recommended? Which job postings support this choice? | RAG for passages, SQL for aggregations, read-only tools, explanations, and abstention |

**Non-goals:** HR platform, candidate selection, personality inference, hiring probability, verification of actual company culture, universal company rankings, large-scale data collection, or advice based on private data belonging to third parties.

### Conceptual Architecture

```mermaid
flowchart TD
    A[Authorized CSV and institutional sources] --> B[Batch ETL and snapshots]
    B --> C[LLM extraction and validation]
    C --> D[PostgreSQL normalized data]
    B --> E[Chunks and lexical/vector index]
    U[Candidate dashboard] --> F[FastAPI]
    F --> G[Workflow and read-only tools]
    G --> D
    G --> E
    D --> H[SQL analysis and matching]
    H --> I[Project optimizer]
    E --> J[RAG with evidence]
    I --> F
    J --> F
    H --> F
    G --> F
```

A modular Python monolith with batch ingestion and separate domains for market intelligence, culture, matching/recommendations, retrieval, LLMs, and evaluation; FastAPI and a Streamlit/Plotly interface consuming the same query layer. Prefer PostgreSQL + pgvector, or use a fallback consisting of SQLite/local indexing plus the pgvector lab. Do not maintain two complete back ends. The interface should include market, profile/configuration, recommendations, and chat pages, with filters and source access across all modules.

**Conceptual data model:** company, job posting, job posting snapshot, document/source, passage, skill, alias, job_skill (classification/evidence), cultural dimension, cultural statement (source type/evidence), fictional profile/session, project, and project_skill. Define keys, constraints, and versions; prevent duplicate versions from being counted as new job postings. Keep stated values separate by source.

**Reference endpoints:** GET /health, POST /ask, GET /market/skills, GET /market/culture, POST /match, POST /recommend. Use typed contracts and permitted filters; results should include the snapshot, denominator, source, rule version, and limitations. The LLM may select predefined query tools, but must not execute arbitrary SQL or commands. Do not send personal profiles to an external provider by default; use fictional examples in the demo.

### Acceptance Criteria

- [ ] Authorized or synthetic dataset clearly identified, with sample, time window, sources, versions, coverage, and bias documented.
- [ ] Reproducible and idempotent ETL; deduplication tested; taxonomy versioned; required/desirable/not-specified classifications and evidence auditable.
- [ ] SQL with verified counts, filters, co-occurrence, and denominators; consistent charts and highlighted missing data.
- [ ] Stated culture analyzed by source type and group, with evidence; absence treated as unknown; no inference of actual culture.
- [ ] Technical and cultural matching kept separate, with transparent weights/intervals and control retained by the candidate.
- [ ] Recommendations include budget, incremental coverage, prerequisites, adjustable estimates, and comparison against a baseline; feasibility tests performed.
- [ ] Lexical/dense/hybrid RAG measured, citations verified, and abstention implemented; controlled SQL tool and minimal LangGraph demonstrated.
- [ ] Evaluation of technical/cultural extraction, RAG (at least 30 questions), and final scenarios (~12), with splits, metrics, denominators, and error examples.
- [ ] Comparison with a direct LLM and provided context when quota allows; no simulated results presented as real in the report.
- [ ] Unit tests, integration tests, CI, Docker, configuration without secrets, security, and logs; README in English and an interactive public demo when feasible, or a static alternative plus video.

**Exploratory targets:** Recall@5 ≥ 0.80 and full RAG answer correctness ≥ 0.70 on the development set, provided these are comparable to the original rubric. For deterministic fixtures, counts and constraints must be correct; no fabricated reference may be accepted by the structural validator. Evaluate extraction and matching without imposing arbitrary precision targets before observing the data. Record targets before the final test, actual results, and failures. Do not claim improvements on the résumé until they have been measured. The project is a portfolio prototype, not a validated commercial product.

## 6. Zero-Cost and Independence Strategy

1. **Initial provider selection:** During Week 1, fill out a provisional assessment sheet with the model, official URL, JSON/tool calling support, quotas, pricing, account requirements, data usage, and limitations. Confirm that no automatic charges will occur; do not enter private data. Run an integration smoke test as early as Week 1 if a safe quota is available. Adapt or switch providers without rewriting the domain layer. A mock allows offline development but does not demonstrate real-world quality. The SDK must not leak into the domain layers.

2. **Adapter:** Define an interface for generation, structured output, and tools, with remote and mock implementations. A second provider or small local model is an extension, only if time and hardware permit. Supporting multiple models from the beginning is not necessary.

3. **Cache:** Use a canonical payload hash containing the provider, model identifier/version, parameters, messages/prompt, schema/prompt version, retrieved context, corpus version, and, where applicable, tools and access scope. Embedding caches must include the content and model/version. Do not store secrets or sensitive payloads. Apply data minimization/redaction before sending or storing content, not merely before displaying logs. Exclude private caches from the demo. Define invalidation rules. Do not use caching to conceal benchmark failures.

4. **Rate limits:** Apply per-session and global limits, maximum call/token counts, timeouts, and limited retries with backoff only for transient failures. When the quota is exhausted, report unavailability and keep local search available.

5. **Offline mode:** Ingestion, retrieval, SQL, and tests must work offline. Use mocks for expected behavior. Public/synthetic recorded responses may demonstrate the offline workflow, but they must be labeled as replays, not real generation.

6. **Hosting:** Check available resources at deployment time. As of 2026-12-24, the Spaces documentation states that creating a new Gradio/Docker Space requires a paid plan, even with Basic CPU and no hourly compute charge. Do not rely on free Hugging Face compute. Render offers a free web service tier according to the documentation consulted, but it has suspension and ephemeral filesystem limitations. Consider an image with a read-only index, no personal data, strict limits, and no assumption of persistent storage. Do not enable billing or publish API keys. If no compatible zero-cost backend is available, GitHub Pages can host static documentation, labeled examples, and a video; it cannot run FastAPI.

7. **Hardware fallback:** Limit corpus size, batch size, and dimensions; reuse embeddings. If necessary, start with a lexical index. Complete the embedding experiment later, avoiding claims that semantic RAG was implemented if it was not.

### 6.1. Deployment on the HostGator VPS (1 vCPU, 2 GB RAM)

Since version 1.5, a major cloud provider is the first candidate for the demonstration (see Week 6), and this VPS is the fallback. The rest of this section applies only if the VPS is used. Its effective capacity depends on the available memory and CPU after accounting for the operating system, administration panel (if any), websites, and other services. Do not modify existing infrastructure without authorization. The project is small (50–100 job postings, 5–15 companies), but the memory used by Python processes, PyTorch/Transformers, Streamlit, and the database may be much larger than the corpus itself. Do not assume that 2 GB can support the entire stack.

**Workload separation:** Development, batch ingestion, corpus embedding generation, tests, training/experiments, and heavy exploratory analysis should run on the local computer. The VPS is a serving environment: receive an authorized and indexed snapshot as a versioned artifact (without private data), execute SQL queries and retrieval, make remote LLM calls, and serve a minimal UI. Avoid local generative inference, persistent heavy PyTorch processes, a database and Streamlit competing for resources without measurement, multiple workers, and a dedicated observability stack.

**Attention to query embeddings:** Precomputing corpus embeddings reduces workload, but does not eliminate the need to convert a new question into a compatible vector. For live semantic RAG, test ONE of the following options:

1. A small CPU/ONNX quantized encoder, using the same version/configuration for both corpus and query embeddings, while checking dimensions, normalization, quality, and memory.
2. An external embedding API, with corpus and queries using the same model/version and with cost/quota confirmed. If using an API, do not send private profiles by default and do not enable billing.
3. If neither option is feasible, provide live lexical retrieval + SQL and semantic examples evaluated locally, explicitly labeled as such. Do not present the lexical fallback as dense retrieval.

Reindex whenever the encoder changes.

**Preferred minimal architecture:** One low-memory FastAPI process, one initial worker, a simple HTML/JS interface served by the same application (or a separate static frontend), SQLite + FTS, and a lightweight vector index in a file if it fits in RAM. Persist the snapshot/index in a volume or read-only artifact. Keep the PostgreSQL/pgvector lab as a required part of local development. Use PostgreSQL on the VPS only if measurements allow it, or use a managed database. Streamlit and Plotly remain in the local lab/dashboard and can be published through a separate service or replace the HTML interface if measurements show they fit. If using a managed database, keep queries parameterized; migrate one backend rather than maintaining two complete implementations simultaneously.

```mermaid
flowchart TD
    A[Local computer: ETL and batch embeddings] --> B[Versioned and authorized snapshot]
    B --> C[VPS: lightweight FastAPI and index]
    U[User: simple UI] --> P[HTTPS with reverse proxy]
    P --> C
    C --> D[Local SQLite or managed PostgreSQL]
    C --> E[Lightweight query embedding or API]
    C --> F[Remote LLM API]
```

**Indicative memory budget, not a measurement:** On a 2 GB machine, reserve headroom for the operating system and existing services before assigning limits. For example, aim to keep approximately 400–500 MiB of available memory under load after starting the application, if compatible with the operating system. A single backend and small-scale SQLite/index can be tested with container limits; the result will depend on the libraries, workers, SSL, database, queries, and processes already installed. Do not rely on swap as a solution for sustained demand; do not change active system configurations without review. Per-process usage estimates are not guarantees.

**Capacity testing and decision criteria (provisional):**

- **Week 1:** Perform an authorized, read-only inventory: OS, storage, available memory (`free -m`), existing services/containers, load (`uptime`, `top`, `df -h`, `docker stats` where applicable), proxy/domain/ports, and Docker availability. Do not restart or remove services. If there is little headroom even without the application, proceed directly to the fallback.
- **Weeks 2–3:** Test locally with similar resource limits and, if permission and space are available, publish a minimal API with a snapshot and no LLM. Add components one at a time; measure baseline/peak memory, CPU, latency, cold start, storage, and errors. Measure lexical and dense retrieval separately; record the configuration.
- **Week 6:** Run an end-to-end smoke test, initially with one simultaneous query. Simulate two sessions if there is enough headroom, run 20 sequential queries, and perform a controlled application restart in an isolated environment. Use mocks for load testing and a small number of real calls to measure provider latency; do not consume API quota in a loop. Do not claim an SLA.
- Keep the VPS if it remains stable under the planned workload, without OOM events/restarts, sustained memory/CPU pressure, or impact on existing services, and if it retains operational headroom. Exploratory headroom target: approximately 400 MiB available during the test; this is not a universal threshold. Record internal and external latency separately, p50/p95 or raw values, and sample size. If it does not meet the criteria, simplify or move a component and repeat a limited test; do not spend the entire study track on infrastructure.
- **Week 10:** Repeat the smoke test and verify access to the link and the static/video fallback. If the VPS is unsuitable, publish the project another way without delaying the technical deliverable.

**Minimum operations:** Use Docker Compose when compatible with the existing infrastructure, with explicit CPU/RAM limits, health checks, restart policy, persistent volumes, log rotation without secrets, and backup/restore tested outside production. Reuse the existing reverse proxy/HTTPS setup when authorized; do not expose PostgreSQL publicly. Use only a public proxy, isolated internal ports, non-root users in containers, request/concurrency controls, timeouts, and secrets exclusively on the server. Validate the firewall and Docker networking; do not assume that UFW alone blocks published ports. CI must test and package without external calls. Deploy manually at first; automate later using narrowly scoped secrets. Use fictional profiles and authorized data.

References: [Docker Compose in production](https://docs.docker.com/compose/how-tos/production/), [resource constraints](https://docs.docker.com/engine/containers/resource_constraints/), [networking and packet filtering](https://docs.docker.com/engine/network/packet-filtering-firewalls/).

### 6.2. Hosting Alternatives (Decision Order)

The priority is to publish without purchasing an additional service. The offers and quotas below were checked on 2026-12-24 and may change; verify them before creating an account, providing a card, sending data, or provisioning resources. Do not activate paid plans or use trials that may charge without authorization. These options are gradual alternatives, not mandatory dependencies.

| Option | What it would host | Advantage | Limitation and decision |
|---|---|---|---|
| Lightweight HostGator + SQLite/index | API, minimal UI, snapshot | Reuses the existing server and Linux/Docker | First attempt, conditional on the 1 vCPU/2 GB test; do not host a local generative LLM. |
| HostGator + Neon Free | API/UI on the VPS; remote PostgreSQL/pgvector | Moves database resource consumption off the VPS while retaining the SQL/vector database setup | Network latency, compute wake-up time, storage/compute/traffic quotas. Use TLS, a small connection pool, and authorized data; it does not solve the heavy encoder workload. [Plans](https://neon.com/docs/introduction/plans), [pgvector and pricing](https://neon.com/pricing). |
| Streamlit Community Cloud | Separate Streamlit dashboard/demo | Free, GitHub integration, offloads the UI from the VPS | Limited resources and possible throttling/unavailability. It can query the VPS API if securely accessible or use a snapshot and a read-only analysis module; do not duplicate the backend. [Documentation](https://docs.streamlit.io/deploy/streamlit-community-cloud) and [limits](https://docs.streamlit.io/deploy/streamlit-community-cloud/manage-your-app). |
| Oracle Cloud Always Free (Ampere A1) | Alternative VPS for Compose, API/UI, and database | The documentation consulted indicates an allocation equivalent to 2 OCPUs and 12 GB RAM under the monthly Always Free A1 quota, offering more memory than the current VPS | Depends on eligibility, regional capacity, ARM64 architecture/dependency compatibility, and possible reclamation due to inactivity; availability is not guaranteed. Provision only resources identified as Always Free, keep backups, and do not enable billing. [Always Free resources](https://docs.oracle.com/pt-br/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm). |
| Render Free | API or small demo | Simple deployment | 15 minutes without traffic leads to suspension; local filesystem is ephemeral, with cold starts and limits. Do not host a persistent database on free disk storage. Render is not a guaranteed capacity upgrade. [Documentation](https://render.com/docs/free). |
| GitHub Pages + labeled video/replay | Documentation, charts, fixed examples | Public portfolio even when the backend is offline | Does not run Python/FastAPI/LLMs. Show an actual recorded execution and authorized dataset. [Documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site). |
| VPS upgrade (HostGator or another provider) | More complete stack | Less need to split components | Last resort, only with an authorized budget; initial estimate: 2 vCPU and 4 GB for a lightweight prototype, 4 vCPU/8 GB for more headroom, without guarantees. Evaluate cost, migration, and performance before subscribing. |

**Recommended choice:** Start with one major cloud provider in Week 6 if its free tier and card requirements are acceptable. Otherwise, use a minimal deployment on HostGator, while keeping the complete PostgreSQL/pgvector and Streamlit setup in development. If the database is the bottleneck, evaluate Neon; if the UI is the bottleneck, consider Streamlit Community Cloud or lightweight HTML; if the entire backend is limited by CPU/RAM, evaluate OCI A1 if available and ARM64 is acceptable. If no free plan is stable, use a portfolio page with a recorded demonstration and reproducible local execution. Do not spend money before measuring. A paid plan or larger VPS is not a requirement for completing the study plan.

## 7. Testing and Security

Testing starts in Week 1. For deterministic code (parsing, validation, caching, chunking, metrics, SQL), write a small failing test, make it pass, then clean up. LLM answers vary, so assess their quality through evaluation sets, not exact-match unit tests.

| Week | What testing adds |
|---|---|
| 1 | pytest basics; schema, error handling, and cache |
| 2 | Chunking, indexing, search, and metrics; basic CI on every push |
| 3 | API contracts, citations, abstention, and integration tests |
| 4 | Fusion, evaluation code, and security cases |
| 5 | Tool selection, arguments, permissions, and limits |
| 6 | End-to-end tests and Docker build in CI |
| 7 | ETL, deduplication, joins, and counts |
| 8 | Negation, ambiguity, and separation of sources |
| 9 | Scores, constraints, and optimizer feasibility |
| 10 | Full regression and end-to-end suite |

Also test ETL quality and counts, aliases, multilabel classification, separation of cultural sources, weights/coverage, optimizer feasibility, and ranking stability. Do not log personal data; separate session state from public caches. The demo must use fictional profiles. Treat external sources as untrusted data, not instructions.

| Type | Objective | Examples |
|---|---|---|
| Unit | Deterministic logic | Chunking, cache key, schema, citation rules, RRF, limits, and parser |
| Integration | Real communication between local components | API, SQL/index, ingestion, persistence, retrieval; the LLM may be simulated |
| Remote smoke test | Contract with a real provider | Small set of JSON and tool calling tests; manual and quota-limited |
| AI evaluation | Quality of probabilistic output | Correctness, relevance, faithfulness, retrieval, abstention |
| Security | Mitigate improper behavior | Malicious instructions in the corpus, invented IDs/URLs, unauthorized tools, invalid arguments, access to data outside the permitted scope |

Treat retrieved text as data, not instructions; delimiting it helps but does not guarantee protection. Restrict access and privileges before the call, and validate outputs after the call. Do not execute model commands or expose keys in the frontend, logs, corpus, or repository. CI must use mocks/fixtures, not external APIs. Store real responses only if the data and terms permit it.

## 8. Delivery Rules and Use of Coding Assistants

A module is complete when its code, tests, and examples run; tests were written alongside the code, not added at the end; objective evidence of learning exists; decisions/limitations are recorded; and Samuel can explain the implementation without assistance. At the end of each milestone, answer in English or Portuguese:

1. What problem did I solve, and why did I choose this approach?
2. What alternative did I compare, how did I measure it, and what did I discover?
3. Where does the solution fail? How would I mitigate that in production?
4. Which changes were suggested by AI, and how did I review, test, and validate them?

Track progress using a weekly checklist. At each milestone, update the portfolio with the skills actually demonstrated. The final README should preferably be in English, with an optional Portuguese summary. Do not imply commercial experience, real production deployment, gains, or metrics that have not been verified.

## 9. Future Development

- **Separate automation project (n8n or similar):** a daily job alert that finds new postings, scores them, updates a tracker, and sends a summary. Kept out of this project because the assistant does not need workflow automation to answer questions.
- Lightweight neural reranking, query rewriting, and contextual retrieval, compared against the hybrid baseline.
- More complete observability, logs, and quality/cost metrics; authentication and cloud infrastructure when necessary.
- More robust FastAPI and CI/CD; React/TypeScript as a demo enhancement.
- MCP and fine-tuning/LoRA only when there is a problem that justifies the technique.
- Extend the Week 2 collector to more sources through independent adapters and incremental integration; respect source terms. Expand only with a representative corpus and larger evaluations.
- Explore dbt/Airflow for pipelines that genuinely require orchestration, Power BI as a separate project, longitudinal time-series analysis, clustering of job-posting profiles (without inferring personality), and OR-Tools for complex constraints.
- Authentication, private data management, deletion/retention, and production observability only when there is a real need and a specific privacy design.

## 10. Revision History

- **0.1:** Initial structure with courses, separate projects, and topic options.
- **1.0:** CPU-first approach, costs, controlled technical corpus, cache and mock, security, and progressive integration.
- **1.1:** Conceptual readings by module with links and estimated time; LLM fundamentals restored; agents required within a minimal scope; vector database lab; expanded evaluation, separated from tests; provider/cost controls; basic CI; publication milestones; and activity-level estimates. Corrected the Hugging Face Spaces assumption and retained a zero-cost demo alternative.
- **1.2:** Changed the final project to Career Intelligence Assistant; gap matrix; extension to 10 weeks; reuse of the first six weeks; new modules for ETL/analytical SQL, cultural NLP, matching, and optimization; benchmark against a chatbot; privacy criteria and incremental publication.
- **1.2 (scope revision):** Detailed the motivation, 13 research/product questions, and 11 use cases, linking them to features and the benchmark; schedule and stack retained.
- **1.3 (intermediate version):** Employability workflow, VPS, flexible adapter, and common contracts; summarized the 1.2 content.
- **1.4:** Uses the revised 1.2 as its complete foundation; integrates an improved weekly workflow, initial contracts, and an earlier smoke test; HostGator VPS with 1 vCPU/2 GB RAM as a conditional candidate; verified free options; lightweight architecture; and capacity benchmark. Retains 10 weeks/140 hours, references, 13 questions, 11 use cases, and acceptance criteria.
- **1.5:** Testing moved to Week 1 with a pytest block, a test-first build order for P1, and a testing step in every week; basic CI moved from Week 6 to Week 2; P0/P1/P2 priorities reassessed; LLM-drafted, human-reviewed labels; weekly demo clip; job searching kept outside the study hours; KV cache reading made optional in Week 6; external API integration added to Week 2 in place of the second chunking strategy; cloud deployment made the first choice in Week 6, with the VPS as fallback; n8n assigned to a future project. Retains 10 weeks/140 hours.

**Decisions still provisional:** Whether Week 6 becomes the finish line. Actual sources and permissions, final taxonomies, weights and effort units, zero-cost provider, sample size, existing VPS configuration/services, and final hosting. Decide at the beginning of each module and test. Version 1.5 is a plan, not a software deliverable or proof of results. The VPS has not yet been accessed or tested; no purchase or configuration has been made.
