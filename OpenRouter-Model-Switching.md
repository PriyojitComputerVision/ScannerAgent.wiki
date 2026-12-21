# OpenRouter model switching

In the next release, **0.3.31**.

When the OpenRouter model you chose fails on the provider's side, ScopeGuard sends the same request to the next model on your list. It does this by itself, for every LLM step (the probe planner, summaries and the golden judge) and for every entry point (the console, MCP and A2A).

## Why

OpenRouter's own `models` list switches models only on downtime and rate limits. A model whose upstream provider answers with an error just fails the request. That happened during the benchmark: NVIDIA answered every request to `nemotron-3-ultra-550b-a55b:free` with `400 "DEGRADED function cannot be invoked"`, so the LLM's probe plan was never used.

## Setting

```env
OPENROUTER_FALLBACK_MODELS=nvidia/nemotron-3.5-super-vl:free=131072,nvidia/nemotron-3.5-lightning:free=65536,nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free=65536
```

- The value is comma-separated, and the models are tried in order, each once.
- Each entry can carry its own output-token cap as `model=tokens`. Use the endpoint's `max_completion_tokens`, which you can find at `openrouter.ai/api/v1/models/<model>/endpoints`.
  - A request that asked for the whole budget (`OPENROUTER_MAX_TOKENS`) gets the fallback's own cap.
  - A smaller request, such as a summary, keeps its size and never goes above the cap.
- `OPENROUTER_PROVIDER_ONLY` applies to every model on the list.
- If you leave it empty, there is no switching.

## When it switches

| Answer | Switches |
|---|---|
| 400 / 429 carrying the upstream provider's answer (e.g. "DEGRADED", "rate-limited upstream") | yes |
| 404 (model gone), 502 / 503 / 504 | yes |
| 429 `free-models-per-day` (your account's daily free-model limit, shared by every model) | no |
| 400 of the request itself (no provider answer), 401 | no |

- **Daily cap:** each extra request counts against `OPENROUTER_DAILY_MAX_CALLS` before it is sent. Once the cap is used up, ScopeGuard stops switching.
- **Log:** every switch is logged with the provider's full answer, for example `OpenRouter model nvidia/nemotron-3-ultra-550b-a55b:free failed (HTTP 400: ... DEGRADED function cannot be invoked); switching to nvidia/nemotron-3.5-super-vl:free.`
- **Where to see the chain:** MCP and A2A callers read it in `scan_policy.llm.fallback_models`. The console's LLM view lists it too.

## Probe planner: models without structured output

The planner now tries three methods in order:
1. JSON schema;
2. tool calling;
3. plain JSON text, validated by Pydantic v2 (`ProbePlan.model_validate_json`).

So a model that can only chat still produces a real plan. The same whitelist of probe types, paths and parameters applies, so free text never becomes a probe. A blank `query_parameter` now means "no parameter". Before, the whole plan was refused.

## Verified

This was tested live during the NVIDIA outage. ScopeGuard switched from the degraded model to `nemotron-3.5-super-vl`, and the LLM's own probe plan ran (11 probes, no fallback to the built-in plan). It found all 14 planted issues of the built-in app.
