# Personal Learning Plan: AI Platform Deep-Dive
 
Goal: build an end-to-end understanding of the AI platform components (evaluation, CI/CD, RAG / knowledge graph, MCP) to support current and upcoming AI work.
 
Paste each item into the coding agent as a prompt. Work top to bottom.
 
---
 
## 1. Evaluation & Metrics Repo
 
### A. Map
- [ ] Give me a high-level map of this repo: main components, entry points, and how eval runs are triggered.
- [ ] Trace the data flow from an input test case to a final metric. Which files handle each step?
- [ ] List the external dependencies (model endpoints, data stores, schedulers) and where each is configured.
 
### B. One eval end to end
- [ ] Pick one real eval suite and walk me through a run, file by file.
- [ ] Where do the test cases and golden datasets come from, how are they versioned, and who maintains them?
- [ ] Show me the scoring logic for each metric type.
 
### C. Metrics
- [ ] List every metric with its definition, formula, and the code that implements it.
- [ ] Which metrics are deterministic and which use an LLM judge? Show me the judge prompts and how scores are calibrated.
- [ ] Where are thresholds and pass/fail criteria set?
- [ ] How is non-determinism handled (multiple runs, seeds, temperature, confidence intervals)?
 
### D. Results & governance
- [ ] How are results stored and kept? Is there a trail linking a model or prompt version to its eval results?
- [ ] Is there regression testing against a stored baseline?
- [ ] Is there monitoring after deployment, or is eval only done before release?
- [ ] What evidence does this produce for model risk or audit reviewers? Where is human review built in?
- [ ] What controls exist for sensitive data in test datasets?
 
### E. Design reasoning
- [ ] From the git history and PRs: what were the major design changes, and why were they made?
- [ ] What known limitations, TODOs, or workarounds are in the code?
- [ ] If we swapped the underlying model, what would break or need recalibrating?
 
---
 
## 2. CI/CD Repo (shared infra)
 
Focus on where the AI project plugs in and what's different about it, not the whole pipeline.
 
### F. Integration points
- [ ] Give me an overview of the pipeline stages and environments (dev → UAT → prod), and how promotion between them works.
- [ ] How does the AI project use this pipeline? Which parts are shared templates and which are configured specifically for the AI project?
- [ ] Is the eval suite called from the pipeline? If so, at which stage, and does a failure block promotion?
- [ ] How are AI-specific artifacts versioned and deployed: prompts, skills, agent configs, model versions?
- [ ] What approval gates exist (manual sign-offs, change tickets), and who approves AI changes?
- [ ] How are secrets and model endpoint credentials handled for each environment?
- [ ] How does rollback work if a deployed AI change misbehaves?
 
### G. Gaps and improvement ideas
- [ ] Where would a generic pipeline fall short for AI deployments, for example no eval gating, prompt changes deployed without versioning, or no drift checks?
 
---
 
## 3. RAG / Knowledge Graph Repo
 
### H. Map
- [ ] Give me a high-level map: ingestion, indexing, retrieval, and serving. Where is each one?
- [ ] Trace one document from source to being retrievable. Which files handle each step?
- [ ] What are the source systems, and how often is the content refreshed?
 
### I. Ingestion & chunking
- [ ] How are documents parsed (PDF, tables, policies)? What happens to tables and images?
- [ ] What's the chunking strategy (size, overlap, structure-aware)? Why was it chosen?
- [ ] What metadata is attached to each chunk (source, version, date, entitlements)?
 
### J. Embeddings & retrieval
- [ ] Which embedding model is used, and where is the vector store configured?
- [ ] Is retrieval dense, keyword, or hybrid? Is there a reranker? Show me the retrieval logic.
- [ ] How are top-k and similarity thresholds set?
 
### K. Knowledge graph
- [ ] What's the graph schema (entity and relationship types), and how are entities extracted?
- [ ] How do graph lookups and vector retrieval combine at query time?
- [ ] How are duplicate or conflicting entities resolved?
 
### L. Quality & governance
- [ ] How is retrieval quality evaluated (recall, precision, groundedness)? Is there a test set?
- [ ] How are citations or source references returned to the user?
- [ ] How is access control enforced, so users only retrieve what they're entitled to see?
- [ ] When a source document is updated or withdrawn, how is stale content removed?
 
### M. Migration angle
- [ ] If the embedding model changed, what would need re-indexing? How would retrieval quality be compared before and after?
 
---
 
## 4. MCP Repo
 
### N. Map
- [ ] List the MCP servers and the tools, resources, and prompts each one exposes.
- [ ] Which transport is used (stdio, HTTP/SSE), and how are servers deployed and discovered?
- [ ] Which agents or clients consume these servers?
 
### O. Tool design
- [ ] Pick one tool and walk through its schema, its implementation, and the backend it calls.
- [ ] How are tool descriptions written? Are there conventions or a template?
- [ ] How are errors, timeouts, and partial results returned to the agent?
 
### P. Security & controls
- [ ] How do authentication and authorization work? Does the tool act as the user or as a service account?
- [ ] Which tools are read-only and which can write or act? How are write actions gated?
- [ ] Is every tool call logged for audit? What gets captured?
- [ ] Are there protections against prompt injection through tool outputs?
 
### Q. Lifecycle
- [ ] How are tool versions managed? How are breaking schema changes handled?
- [ ] How are MCP servers tested (unit tests, contract tests, tests with an agent in the loop)?
 
---
 
## 5. Close It Out (each repo)
 
- [ ] Write a half-page explanation of the repo in your own words.
- [ ] Ask the agent: "Here's my understanding. Correct anything that's wrong or missing."
 
---
 
## 6. Alternative Sources (RAG / MCP)
 
- [ ] **Docs and design material:** architecture diagrams, design docs, wiki pages, tool catalogs. Run the same checklist questions against them with the coding agent.
- [ ] **Ask for a 30-minute walkthrough:** send 5–6 picked questions in advance (for example, entitlements in retrieval, gating of write tools).
- [ ] **Use what you can already see:** MCP tool schemas and descriptions your agents already call; RAG outputs and citations you already receive.
- [ ] **Build a small version yourself:** a minimal RAG (chunking, hybrid retrieval, reranker, small eval set) and a basic MCP server with one read tool and one write tool.
 
**Priority if time is short:** entitlements in retrieval (L) and gating of write tools in MCP (P). These are the key controls from a risk and compliance perspective.
 