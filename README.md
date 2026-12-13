# Daniil · AI Engineering

I build and test local AI systems in Python. I bring a QA perspective to retrieval, model evaluation and inference reliability.

## Featured projects

**[Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant)** · I compared SQLite FTS5 AND and OR on the same Python and Markdown passages. [On 15 synthetic development questions](https://github.com/SadFrog31/local-knowledge-assistant/blob/main/eval/lexical/report.md), OR raised Recall@3 from 6/10 to 10/10. Four of five unsupported questions gained hits. I kept AND as the default.

**[LLM Release Gate](https://github.com/SadFrog31/llm-release-gate)** · I built an offline check that validates paired rankings and recomputes the metrics. [It blocked the search change](https://github.com/SadFrog31/llm-release-gate/blob/main/retrieval/report.json) because the four new unsupported matches violated the frozen rule. [Run the two-minute demo](https://github.com/SadFrog31/llm-release-gate/blob/main/docs/two-minutes.md). A [separate Qwen experiment](https://github.com/SadFrog31/llm-release-gate/blob/main/docs/results.md) found 11 new failed checks across three synthetic cases over two seeds.

**[Durable Inference Service](https://github.com/SadFrog31/durable-inference-service)** · I built a PostgreSQL queue with leases, retries and budget reservations. [A local verification run](https://github.com/SadFrog31/durable-inference-service/blob/main/STATUS.md) passed 37 tests. A separate live Ollama check confirmed duplicate submissions reused one job ID. No sustained load test.

## Other experiments

- [Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent) · [Scripted retries](https://github.com/SadFrog31/test-driven-coding-agent/blob/main/RESULTS.md) raised acceptance from 1/3 to 2/3. The [live model](https://github.com/SadFrog31/test-driven-coding-agent/blob/main/evidence/live/RESULTS.md) solved all three known tasks immediately, leaving retries untested.
- [Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab) · After [template reuse](https://github.com/SadFrog31/model-adaptation-lab/blob/main/audit/README.md), I tested LoRA on [fresh synthetic cases](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/README.md). Top-three hits were 17/32 adapted, 14/32 original and 13/32 prompted. Gains came only from Python identifiers. With 0/12 unfamiliar paraphrases and hits on 3/16 unsupported questions, I [ruled out integration](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/decision.json).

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
