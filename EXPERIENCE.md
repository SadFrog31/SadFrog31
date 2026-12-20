# Daniil Savchenko

**AI Engineer · Python · Retrieval, evaluation and LLM infrastructure** · Prague

[Email](mailto:daniil.savchenko31@gmail.com) · [GitHub](https://github.com/SadFrog31)

Independent portfolio projects. They run locally on public or synthetic data. CI runs on every repository, and saved results replay offline.

**Stack:** Python · PyTorch · Transformers · PEFT/LoRA · Ollama · FastAPI · PostgreSQL · SQLite FTS5 · Pydantic · Docker · pytest · Ruff · uv · GitHub Actions

## Retrieval and evaluation

**[Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant)** · *FastAPI · SQLite FTS5 · Ollama · Docker*

- Built a search API for Markdown and Python files. It validates quotes and their source lines before streaming answers.
- Evaluated keyword search, context-based ranking and a quote check on 240 SQuAD 2.0 questions, measuring both supported answers and abstentions on unanswerable questions.
- Added fuzz and end-to-end tests that every answered quote equals the cited file lines, and documented that answers beyond the 4000-byte evidence cap can be missed.
- Kept strict search as the default (21 of 120 supported, 108 of 120 correct abstentions). Matching any keyword raised support to 87 but cut correct abstentions to 35.
- Compared a Qwen 3.5 9B selector with word matching: 27 against 20 supported quotes, but Qwen answered all 30 unanswerable questions, so it was not adopted.

**[LLM Release Gate](https://github.com/SadFrog31/llm-release-gate)** · *Python · Pydantic · Ollama*

- Built a gate that compares a baseline and a candidate and returns PASS, BLOCK or ERROR with reasons. One new failing check blocks a release even when other checks improve.
- Sealed a held-out study with a hash manifest so its report replays byte for byte. Separated consistent regressions from seed-dependent ones (5 consistent, 1 on a single seed).

**[FastAPI Docs QA](https://github.com/SadFrog31/fastapi-docs-qa)** · *Python · FastAPI · SQLite FTS5 · Nomic · Ollama · Docker · Playwright*

- Built a local question-answering service over the pinned FastAPI 0.115.12 tutorial. It answers with cited source lines, asks for clarification or declines, through a web UI, CLI and API, all checked live in Docker and in the browser.
- Raised retrieval recall@5 from 69% (BM25) to 87% on 34 development questions with rank fusion of BM25 and Nomic embeddings over clauses.
- Ran a blinded human review showing that the action score (44 of 50) overstated quality. About 17 of 50 responses were fully correct, and every answer given without retrieved evidence was wrong.
- Kept a Qwen evidence verifier opt-in after it missed development targets set in advance (33 of 50 expected actions, McNemar p = 0.035).
- Froze the design with a hash manifest and ran 100 held-out questions once. Human-graded success was 41 of 100 for the default and 67 of 100 with the verifier (paired 28 against 2, p < 0.001), although the smaller development review had shown no difference. The verifier stays opt-in pending a cost decision: 4 s answers and 14 of 68 false declines.

## Model adaptation

**[Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab)** · *PyTorch · Transformers · PEFT*

- Fine-tuned a LoRA query rewriter and compared it with the original questions, prompted rewrites and simple search rules on a pinned index.
- The adapter raised top-three hits from 14 to 17 of 32 (sign test p = 0.25). A one-line identifier rule tested afterward reached 20. Added Holm-adjusted p-values for the six sign tests.
- Found overlapping templates in the first study and retested on new wording. Rejected integration after every method missed all 12 new paraphrases.

## Backend and agent infrastructure

**[Durable Inference Service](https://github.com/SadFrog31/durable-inference-service)** · *Python · PostgreSQL · pytest*

- Implemented idempotent job submission, expiring leases fenced by attempt number, and budget reservations made inside transactions.
- Kept model calls outside database transactions and charged uncertain outcomes conservatively. Added graceful shutdown and a queue health command.
- Tested on real PostgreSQL, including contention, lease expiry, killed workers and lost database connections. Added a seeded randomized test that checks budget, lease and terminal-state rules after every step.

**[Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent)** · *Python · Docker · Ollama*

- Built a bounded repair loop that edits one Python file from public tests in a network-isolated, read-only, non-root Docker sandbox.
- Graded each saved patch with independent acceptance tests kept outside the repair loop. A live Qwen run passed all three known tasks on the first edit, so the value of retries is still untested.
- Found two more grader gaps in an audit and wrote a stricter acceptance suite. Regrading the saved patches changed no verdict, and a live rerun produced the same patches.
