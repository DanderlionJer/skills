---
name: claude-api
description: Build, debug, and optimize Claude API / Anthropic SDK applications with best practices
---

# Claude API Skill

Expert guidance for building applications with the Anthropic SDK, including prompt caching, tool use, streaming, and model selection.

## What this skill does

Helps you write correct, efficient Anthropic SDK code:
- Bootstrap new Claude API integrations from scratch
- Debug API errors and unexpected model behavior
- Add prompt caching to reduce cost and latency
- Implement tool use (function calling)
- Set up streaming responses
- Migrate between Claude model versions
- Review existing Claude API code for best practices

## How to use

Trigger this skill when:
- Your file imports `anthropic` or `@anthropic-ai/sdk`
- You're adding or modifying a Claude-powered feature
- You want to tune caching, thinking, tool use, or batch processing
- You need to migrate from an older Claude model (e.g., claude-3-5 → claude-sonnet-4-6)

Run `/claude-api` then describe what you want to build or fix.

## Current models (as of knowledge cutoff)

| Model | ID | Best for |
|---|---|---|
| Claude Opus 4.7 | `claude-opus-4-7` | Most capable, complex reasoning |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Balanced capability and speed |
| Claude Haiku 4.5 | `claude-haiku-4-5-20251001` | Fast, cost-efficient tasks |

Default to the latest Sonnet for most applications.

## Minimal example with prompt caching

```python
import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": "You are a helpful assistant.",
            "cache_control": {"type": "ephemeral"}  # cache the system prompt
        }
    ],
    messages=[{"role": "user", "content": "Hello!"}]
)
print(response.content[0].text)
```

## Prompt caching best practices

- Always cache large, stable content (system prompts, documents, tool definitions)
- Place `cache_control: {"type": "ephemeral"}` on the last block you want cached
- Cache hits are ~10x cheaper and ~5x faster than cache misses
- Minimum cacheable size: 1024 tokens (Sonnet/Opus), 2048 tokens (Haiku)
- Cache TTL: 5 minutes (refreshed on each cache hit)

## Tool use example

```python
tools = [
    {
        "name": "get_weather",
        "description": "Get current weather for a location",
        "input_schema": {
            "type": "object",
            "properties": {
                "location": {"type": "string", "description": "City name"}
            },
            "required": ["location"]
        }
    }
]

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "What's the weather in Tokyo?"}]
)
```

## Streaming example

```python
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a short story"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

## Common issues

| Error | Likely cause | Fix |
|---|---|---|
| `overloaded_error` | API capacity | Retry with exponential backoff |
| `invalid_request_error` on cache | Content too short | Ensure cached block > 1024 tokens |
| Unexpected tool call loop | Missing stop condition | Check `stop_reason == "end_turn"` |
| High latency | No caching on repeated prompts | Add `cache_control` to stable content |

## Tips

- All new apps should include prompt caching — it's free to add and always helps
- For batch processing, use the Batch API (50% cost reduction, async)
- Use `extended thinking` (Opus only) for complex multi-step reasoning tasks
- Check `usage.cache_read_input_tokens` in the response to verify cache hits
