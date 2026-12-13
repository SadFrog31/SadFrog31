# Daniil Savchenko

**AI Engineer** · Prague · [Email](mailto:daniil.savchenko31@gmail.com)

I build and test local AI systems in Python. My QA background drives me to look for the failures behind an improving score.

![Three areas of my work, from document retrieval to model inference and evaluation](architecture.svg)

## Featured projects

### [Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant)

I built a search tool for Python and Markdown files using SQLite FTS5, with optional answers from Ollama.

**Why keep AND search?** On a synthetic development set, OR improved top-three retrieval from 6/10 to 10/10. But it also returned passages for 4 of 5 unsupported questions, up from zero. [Inspect the failures](https://github.com/SadFrog31/local-knowledge-assistant/blob/main/eval/lexical/report.md).

### [LLM Release Gate](https://github.com/SadFrog31/llm-release-gate)

This offline tool checks saved rankings and model responses against fixed release rules.

**The gate blocked the OR change** because of the [new unsupported matches](https://github.com/SadFrog31/llm-release-gate/blob/main/retrieval/report.json). In a [separate Qwen prompt comparison](https://github.com/SadFrog31/llm-release-gate/blob/main/docs/results.md), it flagged 11 newly failing checks across three synthetic questions and two seeds.

### [Durable Inference Service](https://github.com/SadFrog31/durable-inference-service)

A command-line client submits jobs to PostgreSQL. A polling worker handles retries and reserves synthetic budget units before inference.

**What happens if I submit the same job twice?** In a [local Ollama run](https://github.com/SadFrog31/durable-inference-service/blob/main/STATUS.md), identical submissions returned the same job ID before and after generation. The next poll found no work.

## More experiments

**[Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab)** · I kept a LoRA query rewriter out of the assistant. It recovered three extra Python definitions but [missed all 12 unfamiliar paraphrases in the top three](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/decision.json) in a synthetic evaluation.

**[Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent)** · I run proposed Python fixes in Docker with pytest and separate acceptance checks. In a [local model comparison](https://github.com/SadFrog31/test-driven-coding-agent/blob/main/evidence/live/RESULTS.md), all three known tasks passed on the first edit in both modes, so the benefit of retries remains open.

## Tools I use

**Models and retrieval** · PyTorch, Transformers, PEFT, Ollama, SQLite FTS5

**Engineering and testing** · Python, PostgreSQL, Docker, pytest, GitHub Actions
