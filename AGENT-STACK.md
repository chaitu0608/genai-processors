# GenAI Processors in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [google-gemini/genai-processors](https://github.com/google-gemini/genai-processors) by Google · License: Apache-2.0 (see LICENSE).

**Layer:** Brains — The models and frameworks that think: call Gemini, orchestrate flows, run pipelines.

## What it is

Everything is a Processor: an async function from a stream of content parts to a stream of parts. Processors compose with + (chain) and // (parallel), so you build real-time pipelines — live audio agents, research loops, multi-step generation — that stream end to end.

## Its job in a swarm

The pipeline brain. Use it when a swarm step must run sub-tasks in parallel or stream partial results between agents with low latency.

## Install

```bash
pip install genai-processors
```

## Quick start

```python
import asyncio, os
from genai_processors import content_api, processor, streams
from genai_processors.core import genai_model

@processor.part_processor_function
async def add_context(part: content_api.ProcessorPart):
    yield "Answer in one sentence. "
    yield part

model = genai_model.GenaiModel(api_key=os.environ["GEMINI_API_KEY"],
                               model_name="gemini-flash-latest")
pipeline = add_context + model      # + chains, // runs in parallel

async def main():
    async for part in pipeline(streams.stream_content(["What is an agent swarm?"])):
        print(part.text, end="")

asyncio.run(main())
```

## Wiring it in, step by step

1. pip install genai-processors (Python 3.10–3.13) and set GEMINI_API_KEY.
2. Wrap each step as a Processor (or PartProcessor for per-part work).
3. Compose with + and //.
4. Feed a stream in and consume parts as they arrive.

## Works well with

- **LangExtract** — Turns messy text into structured data and links every field to its exact source span. ([mirror](https://github.com/chaitu0608/langextract))
- **Crawl4AI** — Open-source crawler that turns any website into LLM-ready Markdown. ([mirror](https://github.com/chaitu0608/crawl4ai))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `python3 -c "import genai_processors"` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/google-gemini/genai-processors
