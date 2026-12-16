# Daniil Savchenko

**AI Engineer · Python · Retrieval, evaluation and LLM infrastructure** · Prague

I build local LLM systems and the evaluation that decides whether they ship. My work covers retrieval with source-checked answers, fine-tuning experiments, durable inference queues and release gates. Each result in these repositories can be replayed offline, and I keep negative results when the data calls for them.

[Email](mailto:daniil.savchenko31@gmail.com) · [Project experience](EXPERIENCE.md)

**Stack:** Python · PyTorch · Transformers · PEFT/LoRA · Ollama · FastAPI · PostgreSQL · SQLite FTS5 · Pydantic · Docker · pytest · Ruff · uv · GitHub Actions

## Featured projects

| Project | What it shows | Key result |
| --- | --- | --- |
| [Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant) | RAG with validated, line-cited quotes and a streaming API | Kept strict search after 240 held-out questions showed broader search trading abstention for recall |
| [FastAPI Docs QA](https://github.com/SadFrog31/fastapi-docs-qa) | Version-pinned docs QA with line citations, blinded human review and a frozen held-out test | On 100 held-out questions, human-graded success was 41% for the default and 67% for an opt-in evidence check |
| [Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab) | LoRA fine-tuning judged against simple baselines | Rejected the adapter: a one-line rule beat it, and neither handled new paraphrases |
| [Durable Inference Service](https://github.com/SadFrog31/durable-inference-service) | Job queue for local inference on PostgreSQL | Idempotent jobs, fenced leases and budget reservations, tested against real PostgreSQL |
| [LLM Release Gate](https://github.com/SadFrog31/llm-release-gate) | Regression gate for model releases | Sealed held-out study that replays byte for byte; separates consistent from seed-dependent regressions |
| [Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent) | Bounded code-repair loop in a Docker sandbox | Independent acceptance tests on the replayed patch, kept separate from the repair loop |

### Local Knowledge Assistant

Searches Markdown and Python files and answers with quotes tied to exact source lines. Quotes are validated before the API streams them.

- On [240 SQuAD 2.0 questions](https://github.com/SadFrog31/local-knowledge-assistant/tree/main/eval/application-v2), strict keyword search returned **21 supported quotes out of 120** and correctly declined **108 of 120** unanswerable questions. Matching any keyword raised support to 87 but cut correct abstentions to 35, so I kept the conservative default.
- In an [earlier comparison](https://github.com/SadFrog31/local-knowledge-assistant/blob/main/eval/application-v1-ollama/README.md), Qwen 3.5 9B found 27 supported quotes against 20 for word matching, but it answered all 30 unanswerable questions.

*FastAPI · SQLite FTS5 · Ollama · Docker*

### FastAPI Docs QA

Answers questions from the pinned FastAPI 0.115.12 tutorial with cited source lines, a clarifying question or a decline. It runs locally as a web app, CLI and API.

- On development data, choosing the expected action 44 of 50 times looked strong, but [blinded human review](https://github.com/SadFrog31/fastapi-docs-qa/blob/main/DECISIONS.md#human-review-results) estimated only about 17 of 50 responses fully correct.
- I froze the design with a hash manifest, then ran [100 held-out questions](https://github.com/SadFrog31/fastapi-docs-qa/blob/main/DECISIONS.md#held-out-results-m8) once. Human-graded success was **41 of 100** for the default and **67 of 100** for an opt-in Qwen evidence check (paired 28 against 2), which declined every unanswerable question but took ten times as long and declined more answerable ones. One summary bug fixed after the run is recorded as a deviation.

*FastAPI · SQLite FTS5 · Nomic · Ollama · Docker*

### Model Adaptation Lab

Tests whether a LoRA-tuned Qwen model rewrites search queries better than the original question, a prompted rewrite or simple rules.

- The adapter found the target in the top three for **17 of 32** clear requests, up from 14. A paired sign test gave p = 0.25.
- Every gain came from Python identifiers. A [simple extraction rule tested afterward](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/README.md#post-hoc-controls) reached 20. All methods missed the 12 new paraphrases, so the model was not integrated.

*PyTorch · Transformers · PEFT*

### Durable Inference Service

A CLI and polling workers that run local model jobs through a PostgreSQL queue.

- Idempotent submission, expiring leases fenced by attempt number, and budget reservations made inside transactions. Uncertain outcomes are charged conservatively.
- Tests run on real PostgreSQL, including contention, lease expiry and killed workers. In a [local Ollama run](https://github.com/SadFrog31/durable-inference-service/blob/main/STATUS.md#live-observations), duplicate submissions returned the same job ID before and after generation.

*Python · PostgreSQL · pytest*

### More projects

- **[LLM Release Gate](https://github.com/SadFrog31/llm-release-gate):** compares a baseline and a candidate and returns PASS, BLOCK or ERROR with reasons. One new failing check blocks a release even if other checks improve. *Pydantic · Ollama*
- **[Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent):** repairs a Python file from public tests in a network-isolated, read-only Docker sandbox. A live Qwen run passed all three known tasks on the first edit, so the value of retries is still untested. *Docker · Ollama*

## How I work

- **Evaluation first.** Datasets, metrics and thresholds are frozen before held-out runs, and post-hoc analyses are labeled as such.
- **Reproducible.** Saved outputs replay offline, and CI runs on every repository.
- **Honest reporting.** Scripted, mocked and live-model results are reported separately, with their limitations.
