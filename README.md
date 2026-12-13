# Daniil Savchenko

**AI Engineer** · Prague · [Email](mailto:daniil.savchenko31@gmail.com)

I build local AI systems in Python, from document search and model inference to release checks for LLMs.

![Three areas of my work, from document retrieval to model inference and evaluation](architecture.svg)

## Featured projects

### [Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant)

I built a local FastAPI service that searches Python and Markdown files, validates citations and streams quoted answers. It supports a lexical baseline and optional Ollama inference.

**Why I kept the lexical default.** On [60 held-out SQuAD questions](https://github.com/SadFrog31/local-knowledge-assistant/blob/35b51eeaea8280e0eb49a1617e6d9b8d24810b6f/eval/application-v1-ollama/README.md), Qwen 3.5 9B returned 27 supported quotes versus 20 for the lexical selector. But it answered all 30 unanswerable questions, including eight where the lexical selector correctly abstained.

The [Docker demo](https://github.com/SadFrog31/local-knowledge-assistant/blob/35b51eeaea8280e0eb49a1617e6d9b8d24810b6f/eval/application-v1-http/README.md) handled 200 local HTTP requests at concurrency four with zero errors and 9.03 ms p95 latency using lexical selection.

### [LLM Release Gate](https://github.com/SadFrog31/llm-release-gate)

This offline tool checks saved rankings and model responses against fixed release rules.

**The gate blocked the OR change** because of the [new unsupported matches](https://github.com/SadFrog31/llm-release-gate/blob/main/retrieval/report.json). In a [separate Qwen prompt comparison](https://github.com/SadFrog31/llm-release-gate/blob/main/docs/results.md), it flagged 11 newly failing checks across three synthetic questions and two seeds.

### [Durable Inference Service](https://github.com/SadFrog31/durable-inference-service)

A command-line client submits jobs to PostgreSQL. A polling worker handles retries and reserves synthetic budget units before inference.

**What happens if I submit the same job twice?** In a [local Ollama run](https://github.com/SadFrog31/durable-inference-service/blob/main/STATUS.md), identical submissions returned the same job ID before and after generation. The next poll found no work.

## More experiments

### [Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab)

**Can LoRA improve document search?** I compared a fine-tuned query rewriter with the original search on synthetic questions.

> **Top-three hits rose from 14/32 to 17/32.** All gains came from Python identifiers. The rewriter missed all 12 unfamiliar paraphrases, so I [kept the original search](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/decision.json).

### [Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent)

**Do retries help a coding agent fix bugs?** I compared single-edit and retry modes using a local model and Docker-isolated Python tests.

> **3/3 known tasks passed on the first edit** in both modes. The agent never needed a retry, so [the comparison](https://github.com/SadFrog31/test-driven-coding-agent/blob/main/evidence/live/RESULTS.md) leaves that question open.

## Tools I use

**Models and retrieval** · PyTorch, Transformers, PEFT, Ollama, SQLite FTS5

**Engineering and testing** · Python, PostgreSQL, Docker, pytest, GitHub Actions
