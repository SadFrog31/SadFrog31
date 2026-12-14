# Daniil Savchenko · Prague

I build and evaluate local AI systems in Python. My main project searches Markdown and Python files and returns quotes tied to source lines.

[Project experience](EXPERIENCE.md) · [Email](mailto:daniil.savchenko31@gmail.com)

## [Local Knowledge Assistant](https://github.com/SadFrog31/local-knowledge-assistant)

The default search requires every keyword. On [240 SQuAD 2.0 questions](https://github.com/SadFrog31/local-knowledge-assistant/tree/main/eval/application-v2), it returned **21 supported quotes out of 120** and correctly declined **108 of 120** questions labeled unanswerable. Matching any keyword raised support to 87 but cut correct abstentions to 35. Combining keyword and context rankings supported 83. I kept strict search for conservative use.

In an [earlier comparison](https://github.com/SadFrog31/local-knowledge-assistant/blob/main/eval/application-v1-ollama/README.md) with broad search, Qwen 3.5 9B found 27 supported quotes out of 30 against 20 for word matching. It answered all 30 unanswerable questions. The service streams chunks of a finished, validated quote.

## [Model Adaptation Lab](https://github.com/SadFrog31/model-adaptation-lab)

I tested whether a fine-tuned model could rewrite search queries. It found the target in the first three results for **17 of 32** clear requests, up from 14. Every gain came from Python identifiers. A [simple extraction rule tested afterward](https://github.com/SadFrog31/model-adaptation-lab/blob/main/v2/README.md#post-hoc-controls) reached 20. Both methods missed all 12 new paraphrases, so I left the model out of the assistant.

## [Durable Inference Service](https://github.com/SadFrog31/durable-inference-service)

PostgreSQL coordinates workers and rejects late results. In a [local Ollama run](https://github.com/SadFrog31/durable-inference-service/blob/main/STATUS.md#live-observations), duplicate submissions returned the same job ID before and after generation. A crash can still cause repeated model work.

## Other projects

[LLM Release Gate](https://github.com/SadFrog31/llm-release-gate) checks saved rankings and structured responses for regressions. [Test-Driven Coding Agent](https://github.com/SadFrog31/test-driven-coding-agent) replays small Python repairs in Docker. The three known tasks passed on the first model edit, leaving the value of retries open.

## How I use AI tools

I use Codex to draft code, tests and documentation. The repositories include automated checks, saved outputs and replay commands so readers can verify the claims. Scripted demonstrations, model runs and follow-up analyses are labeled separately.
