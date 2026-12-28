# Agent Memory CLI

Lightweight CLI to extract and manage agent memory blocks from LLM responses.

Works with the [Agent Memory Protocol](https://github.com/AtlasTheGrey/agent-memory-protocol) and similar self-describing memory formats. Designed for people running local or self-hosted agents (Ollama, local Claude-compatible tools, ComfyUI workflows, etc.) who need persistent, portable, human-readable memory without vendor lock-in or extra model calls.

## Why this exists

Most agent memory systems either require a specific platform or add latency and cost. This extractor pulls structured memory blocks out of ordinary model responses so the same memory can be stored, versioned, and reused across tools. It pairs with the open protocol that defines the block format.

## Usage

```bash
python3 extract.py examples/sample-response.txt
```

Sample input is included at `examples/sample-response.txt`.

## Protocol

https://github.com/AtlasTheGrey/agent-memory-protocol

## Status

Public, MIT-licensed. Minimal, dependency-free extractor. Intended as a practical building block for local-first agent workflows.

## License

MIT
