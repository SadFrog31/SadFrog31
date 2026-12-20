# Daniil Savchenko

**AI Engineer · Python · Retrieval, LLM evaluation and inference infrastructure** · Prague (CET) · open to EU and US remote

I build LLM search and inference services in Python, and I measure whether they work before they ship. When the data says a change isn't ready, I block it and write down why.

[Email](mailto:daniil.savchenko31@gmail.com) · [Project experience](EXPERIENCE.md)
<!-- CV slot: add " · [CV](<link to PDF>)" to the line above once the PDF is uploaded. -->

Each project has tests, CI and reproducible results, and I keep improving them: see each repo's changelog.

**Stack:** Python · FastAPI · PostgreSQL · SQLite FTS5 · Qdrant · Ollama · OpenAI-compatible APIs · PyTorch · Transformers · PEFT/LoRA · Pydantic · Prometheus · OpenTelemetry · Docker · pytest · GitHub Actions

## Featured projects

| Project | What it does | Key result |
| --- | --- | --- |
| [FastAPI Docs QA](https://github.com/SadFrog31/fastapi-docs-qa) | Docs assistant that answers with cited source lines, asks to clarify or declines | Shipped a strict mode as an option: it raised blind-graded success (one grader) from 41 to 67 of 100 held-out questions, nearly half of that from correct declines, at ten times the latency |
| [Durable Inference Service](https://github.com/SadFrog31/durable-inference-service) | PostgreSQL job queue for LLM inference with budgets, metrics and tracing | In a 397-job smoke run with the fake provider, PostgreSQL, Prometheus and Jaeger each counted 397 jobs |
| [Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant) | Local search over code and docs with validated, line-cited quotes | Kept strict search: it declined 108 of 120 impossible questions (broader search: 35), though it supported only 21 of 120 answerable ones |
| [LLM Release Gate](https://github.com/SadFrog31/llm-release-gate) | PASS/BLOCK/ERROR check for LLM and search changes | On a 15-question development suite, blocked a search change that found 10 of 10 relevant passages (up from 6) but also matched 4 of 5 unanswerable questions |
| [Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab) | LoRA fine-tuning tested against simple baselines | Recommended against the adapter: its gain was within chance and it missed every new paraphrase |
| [Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent) | Code-repair loop with independent acceptance tests in Docker | Found and closed a gap in its own grader that let a sorting bug pass; a later audit found two more, and the saved live patches still passed when regraded |

### FastAPI Docs QA

Answers questions from the pinned FastAPI 0.115.12 tutorial with cited source lines, a clarifying question or a decline. It runs locally as a web app, CLI and API.

- I froze the design with a hash manifest, then ran [100 held-out questions](https://github.com/SadFrog31/fastapi-docs-qa/blob/main/DECISIONS.md#held-out-results-m8) once, graded blind by me as the only grader. Fully correct answers were **41 of 100** for the default and **67 of 100** for an opt-in Qwen evidence check. Declining all 16 unanswerable questions gave 12 of those 26 points. The check cost 14 false declines and ten times the latency, so it stays optional. One summary bug fixed after the run is recorded as a deviation.
- On development data, choosing the expected action 44 of 50 times looked strong, but [blinded review](https://github.com/SadFrog31/fastapi-docs-qa/blob/main/DECISIONS.md#human-review-results) of a 31-answer sample estimated only about 17 of 50 fully correct.

*FastAPI · SQLite FTS5 · Nomic · Ollama · Docker*

### Durable Inference Service

A CLI and polling workers that run LLM jobs through a PostgreSQL queue, with local Ollama or any OpenAI-compatible API.

- Duplicate submissions become one job, leases are fenced by attempt number, and budgets are reserved inside transactions. Tests run on real PostgreSQL, including contention, lease expiry and killed workers.
- Optional Prometheus metrics, OpenTelemetry traces and a Grafana dashboard. In a [397-job smoke run](https://github.com/SadFrog31/durable-inference-service#observability-real-postgresql-fake-provider) with the fake provider, all three counted 397 jobs. Sustained load is still untested.

*Python · PostgreSQL · Prometheus · OpenTelemetry · Docker*

### Local Knowledge Assistant

Searches Markdown and Python files and answers with quotes tied to exact source lines. Quotes are validated before the API streams them.

- On [240 SQuAD 2.0 questions](https://github.com/SadFrog31/local-knowledge-assistant/tree/main/eval/application-v2), strict keyword search returned **21 supported quotes out of 120** and correctly declined **108 of 120** unanswerable questions. Matching any keyword raised support to 87 but cut correct declines to 35, so I kept the conservative default.
- In an earlier 60-question comparison, Qwen 3.5 9B supported 27 of 30 answerable questions against 20 for word matching, but it answered all 30 unanswerable ones. Qdrant is available as an optional vector store.

*FastAPI · SQLite FTS5 · Qdrant · Ollama · Docker*

### Model Adaptation Lab

Tests whether a LoRA-tuned Qwen model rewrites search queries better than the original question, a prompted rewrite or simple rules.

- The adapter found the target in the top three for **17 of 32** clear requests, up from 14 (sign test p = 0.25). Every gain came from Python identifiers, and it missed all 12 new paraphrases.
- A [simple extraction rule tested afterward](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/README.md#post-hoc-controls) reached 20 with no model call, though it also missed every paraphrase and returned passages for 4 of 16 unanswerable questions (the adapter: 3). I recommended against integrating the adapter.

*PyTorch · Transformers · PEFT*

### More projects

- **[LLM Release Gate](https://github.com/SadFrog31/llm-release-gate):** compares a baseline and a candidate and returns PASS, BLOCK or ERROR with reasons. One new failing check blocks a release even if other checks improve. *Pydantic · Ollama*
- **[Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent):** repairs a Python file from public tests in a network-isolated, read-only Docker sandbox, then replays the patch against independent tests. A live Qwen run passed all three known tasks on the first edit, and a rerun gave the same patches, so the value of retries is still untested. *Docker · Ollama*

## Latest audit (December 2026)

I audited my own evaluation and test code across all six repositories. Published results and frozen reports were left unchanged; new checks were added beside them.

- **Durable Inference Service:** added a seeded randomized test on real PostgreSQL that checks budget, lease and terminal-state rules after every step. Faults I injected in scratch copies were caught, except one that is redundant because settlement repeats the same check.
- **Local Knowledge Assistant:** added a 4,000-input fuzz of citation validation and an end-to-end check that every answered quote equals the cited file lines. This also documented a limit: answers beyond the 4000-byte evidence cap can be missed.
- **Model Adaptation Lab:** added Holm-adjusted p-values to the six sign tests. Matching any keyword still held (adjusted p = 0.0002). The identifier rule I chose after seeing results did not (raw 0.031, adjusted 0.16).
- **Test-Driven Coding Agent:** found two more wrong repairs the grader accepted and wrote a stricter acceptance suite. Regrading the saved patches changed no verdict, and a live rerun produced the same patches.
- **All six repositories:** CI actions pinned to commit hashes and weekly dependency updates.

## How I work

- **Evaluation first.** Datasets, metrics and thresholds are frozen before held-out runs, and post-hoc analyses are labeled as such.
- **Reproducible.** Saved outputs replay offline, and CI runs on every repository.
- **Honest reporting.** Scripted, mocked and live-model results are reported separately, with their limitations.

**Languages:** Ukrainian and Russian (native) · English (upper-intermediate to advanced) · Czech (upper-intermediate)
