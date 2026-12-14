# Daniil Savchenko

**AI engineering project experience** · Prague · [Email](mailto:daniil.savchenko31@gmail.com) · [GitHub](https://github.com/SadFrog31)

These are independent portfolio projects. They run locally and use public or synthetic test data.

## Retrieval and evaluation

[Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant) · Python, FastAPI, SQLite FTS5, Ollama

- Built a search API for Markdown and Python files. Validated quote boundaries and source references before streaming answers.
- Compared keyword search, context-based ranking and an extra check on selected quotes across 450 passages. Measured both correct answers and the cost of answering unsupported questions.
- Documented why the system still misses many answerable questions and why a more permissive default would be risky.

## Model adaptation

[Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab) · PyTorch, Transformers, PEFT

- Evaluated a LoRA query rewriter against the original questions, prompted rewrites and simple search rules.
- Identified overlapping templates in the first study. Tested new wording and rejected integration after the model missed all 12 unfamiliar paraphrases.

## Backend engineering

[Durable Inference Service](https://github.com/SadFrog31/durable-inference-service) · Python, PostgreSQL, pytest

- Implemented job deduplication, expiring leases and transactional reservations for a shared synthetic budget.
- Kept generation outside database transactions. Used attempt numbers and database time to reject late completions.
- Added structured worker events and simulated database connection failures to test recovery.

## Additional work

[Release checks](https://github.com/SadFrog31/llm-release-gate) compare structured predictions and rankings. [Patch replay](https://github.com/SadFrog31/test-driven-coding-agent) separates public repair tests from independent acceptance checks.
