# Daniil · AI Engineering

I build and test local AI systems in Python. I bring a QA perspective to retrieval, model evaluation and inference reliability.

## Selected projects

| Project | Problem | What I built | Evidence and limits |
| --- | --- | --- | --- |
| [Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant) | Search local docs and code | Line-level citations and retrieval benchmarks | [Synthetic benchmark](https://github.com/SadFrog31/local-knowledge-assistant/blob/main/docs/evaluation.md) · Top-three retrieval reached 80/80 with embeddings vs. 52/80 with FTS5. Embeddings also returned hits on 20/20 unanswerable queries. |
| [LLM Release Gate](https://github.com/SadFrog31/llm-release-gate) | Catch prompt regressions | Paired checks for policy decisions, facts, citations and abstention | [Live Qwen experiment](https://github.com/SadFrog31/llm-release-gate/blob/main/docs/results.md) · Blocked a prompt after 11 new failed checks across 3 of 12 synthetic questions over two seeds. Some failures overlap. |
| [Durable Inference Service](https://github.com/SadFrog31/durable-inference-service) | Recover jobs and deduplicate requests | PostgreSQL queue with expiring leases, retries and budget reservations | [Process test](https://github.com/SadFrog31/durable-inference-service/blob/main/README.md#verification) · Recovered a job after worker termination. [Live Ollama check](https://github.com/SadFrog31/durable-inference-service/blob/main/STATUS.md) · Duplicate submissions reused one job ID. No sustained load test. |
| [Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent) | Test patch retries | Docker-isolated pytest runs and independent patch acceptance | [Scripted edits](https://github.com/SadFrog31/test-driven-coding-agent/blob/main/RESULTS.md) · Retries raised acceptance from 1/3 to 2/3. [Live model](https://github.com/SadFrog31/test-driven-coding-agent/blob/main/evidence/live/RESULTS.md) · Both modes solved 3/3 known tasks on the first edit, leaving retries untested. |
| [Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab) | Improve query rewriting | LoRA training, export checks and a held-out comparison | [Synthetic robustness benchmark](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/README.md) · Top-three hits on clear queries were 17/32 adapted, 14/32 original and 13/32 prompted. |

**Decision · Keep original search.** The [first benchmark reused templates](https://github.com/SadFrog31/model-adaptation-lab/blob/main/audit/README.md). On [new cases](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/decision.json), all three gains over original search came from Python identifiers. The adapter missed all 12 unfamiliar paraphrases and returned passages for 3/16 unsupported questions. I ruled out integration.

**Tools** · Python, PyTorch, Transformers, PEFT, Ollama, SQLite FTS5, PostgreSQL, Docker, pytest and GitHub Actions.

<details>
<summary>QA background and languages</summary>

I use risk-based test design, manual and exploratory testing, regression and smoke tests, defect analysis, and API and SQL checks. I’m developing my Playwright, API automation and CI testing skills.

- Ukrainian, Native
- Russian, Native
- English, Upper-Intermediate to Advanced
- Czech, Upper-Intermediate

</details>

- Email: `daniil.savchenko31@gmail.com`
- Location: `Prague, Czechia`
