# Tool Use Detail: Mid-Conversation Tool Changes and Advisor

Detail for `shared/tool-use-concepts.md`. Open when adding/removing/redefining tools mid-conversation, or when configuring, pairing, replaying, or removing the advisor tool.

## Mid-conversation tool changes (Beta)

**Beta header `inline-tools-2026-09-15` (by value or by reference) or `mid-conversation-tool-changes-2026-07-01` (by reference; the only one on Bedrock Mantle and Vertex); Claude Opus 5, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 4.8, Claude Fable 5, Claude Fable 5.1, Claude Fable 5.2, Claude Mythos 5, Claude Mythos 5.1, Claude Mythos 5.2, Claude Sonnet 5.6, Claude Sonnet 5.5, and Claude Haiku 5.5 - not Claude Sonnet 5; availability: `shared/platform-availability.md`.** Normally `tools` is fixed for a conversation's lifetime - editing it changes the very front of the prompt prefix and invalidates the entire cache (see `shared/prompt-caching.md` § Invalidation hierarchy). This feature lets you add and remove tools between turns while the cached prefix survives.

Both operations are content blocks on a `{"role": "system", ...}` message appended to `messages[]`. On the Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) and Microsoft Foundry, `inline-tools-2026-09-15` covers these changes too, and a `tool_addition` can carry a full definition instead (below). These examples name a tool with a `tool_reference`:

```python
# Removal - must sit immediately before an assistant message, or last in messages.
{"role": "system", "content": [
    {"type": "tool_removal", "tool": {"type": "tool_reference", "name": "get_weather"}},
]}

# Addition - surfaces a tool declared up front with defer_loading.
{"role": "system", "content": [
    {"type": "tool_addition", "tool": {"type": "tool_reference", "name": "get_forecast"}},
]}
```

**A tool you add by reference must already be declared in `tools[]`, with `"defer_loading": True` if it starts hidden.** Deferred tools are known to the request but not loaded into the model's context until a `tool_addition` surfaces them:

```python
tools = [
    {"name": "get_weather", "description": "Get weather",
     "input_schema": {"type": "object", "properties": {"city": {"type": "string"}}}},
    {"name": "get_forecast", "description": "Get 5-day forecast",
     "input_schema": {"type": "object", "properties": {"city": {"type": "string"}}},
     "defer_loading": True},
]
```

**To change a tool's definition**, under `inline-tools-2026-09-15` (Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Microsoft Foundry) send a `tool_addition` whose `tool` is `{"type": "tool_definition", "definition": {...}}`: it replaces the earlier definition of that name from there on, and `tools[]` stays as first sent (`shared/preserved-thinking-migration/causes.md`). During the beta, the computer use and browser use tools can't be defined this way: declare those in `tools` and add them by reference. Without that beta, no block can change a tool under the same name: keep each tool's text frozen for the conversation and roll new text out in a new conversation. Editing the entry in `tools[]` restarts the cache and invalidates earlier thinking blocks: sending them back returns a 400 on every account on Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 and Claude Mythos 5.2, and possibly on other models that run the check (`shared/error-codes.md`).

> Warning: Earlier previews used a different beta header and different block shapes; both are deprecated. Use `inline-tools-2026-09-15` or `mid-conversation-tool-changes-2026-07-01` with `tool_addition` / `tool_removal`.

The SDKs type these blocks on `client.beta.messages`.

**Choosing between this and tool search:** tool search is for *discovery* - Claude finds what it needs from a large library on its own. Mid-conversation tool changes are for *control* - your application decides the tool set has changed (a mode switch, a resource that became available, a capability you want to revoke) and says so explicitly.

---

## Server-Side Tools: Advisor (Beta)

The advisor tool pairs a faster, lower-cost **executor** model (the top-level `model` on the request) with a higher-intelligence **advisor** model (the `model` field inside the tool definition) that provides strategic guidance mid-generation. The executor does most of the token generation; the advisor is consulted for planning. Availability: see `shared/platform-availability.md`.

### Tool Definition

```json
{
  "type": "advisor_20260301",
  "name": "advisor",
  "model": "claude-opus-5-6"
}
```

Optional fields on the tool definition:

- `max_uses` - cap on advisor consultations per request. Exceeding it makes the `advisor_tool_result` block's `content` the error object `{"type": "advisor_tool_result_error", "error_code": "max_uses_exceeded"}` - the third member of the content union in the payload-shape table below.
- `max_tokens` - bounds the advisor's total output (thinking + text) per call. At the cap the result block carries `stop_reason: "max_tokens"` and a truncation note is appended to the advice the executor sees; the server also emits a remaining-tokens budget block in the advisor's prompt so it self-shapes toward the cap.
- `caching` - cache-control for the advisor's own prompt, same shape as a cache breakpoint: `"caching": {"type": "ephemeral", "ttl": "5m"}` (`ttl` is `"5m"` or `"1h"`, default `"5m"`). Each call writes a cache entry at that TTL so later calls in the conversation read the stable prefix. Omitted = advisor prompt not cached.

**The advisor model must be at least as capable as the executor.** An invalid pairing returns `400 invalid_request_error`. So does an advisor that requires data retention, such as Claude Opus 5.6, when the organization doesn't meet that requirement: use `claude-opus-5-5` there. Valid pairs:

| Executor (request `model`) | Valid advisor (tool `model`) |
|---|---|
| `claude-haiku-4-5` / `claude-sonnet-4-6` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`, or `claude-sonnet-4-6` |
| `claude-sonnet-5` / `claude-haiku-5-5` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-sonnet-5-5`, `claude-sonnet-5`, or `claude-haiku-5-5` |
| `claude-opus-4-6` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, or `claude-haiku-5-5` |
| `claude-opus-4-7` / `claude-opus-4-8` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, or `claude-sonnet-5-5` |
| `claude-opus-5-6` / `claude-sonnet-5-6` / `claude-opus-5-5` / `claude-opus-5` / `claude-fable-5` / `claude-mythos-5` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-opus-5-5`, or `claude-opus-5`; a `claude-sonnet-5-6` executor also accepts itself |
| `claude-fable-5-1` / `claude-mythos-5-1` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, or `claude-fable-5-1` - and these executors (like `claude-opus-5-6`, `claude-sonnet-5-6` and `claude-opus-5-5`) reject forced `tool_choice`, so nudge the advisor call from the prompt |
| `claude-fable-5-2` / `claude-mythos-5-2` | `claude-mythos-5-2` or `claude-fable-5-2` only - any other advisor, `claude-fable-5-1` and `claude-mythos-5-1` included, returns a 400; these executors reject forced `tool_choice` too |
| `claude-sonnet-5-5` | `claude-mythos-5-2`, `claude-fable-5-2`, `claude-mythos-5-1`, `claude-fable-5-1`, `claude-mythos-5`, `claude-fable-5`, `claude-opus-5-6`, `claude-sonnet-5-6`, `claude-opus-5-5`, `claude-opus-5`, or `claude-sonnet-5-5` - Claude Opus 4.8 / 4.7 / 4.6, Claude Sonnet 5, and Sonnet 4.6 advisors return a 400; every accepted advisor returns the encrypted `advisor_redacted_result`, and this executor rejects forced `tool_choice`, so nudge the advisor call from the prompt |

> Warning: **The advisor's payload shape differs by advisor model.** The response block is always `advisor_tool_result`; what varies is its **`content`**, a discriminated union:
>
> | `content` type | Fields | When |
> |---|---|---|
> | `advisor_result` | `text`, `stop_reason` | Advisor returns plaintext (e.g. Opus 4.8) |
> | `advisor_redacted_result` | `encrypted_content`, `stop_reason` | Advisor returns encrypted output - Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5, Claude Mythos 5, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Haiku 5.5 |
> | `advisor_tool_result_error` | `error_code` | Consultation failed - `max_uses_exceeded`, `prompt_too_long`, `too_many_requests`, `overloaded`, `unavailable`, `execution_time_exceeded`, or `model_not_found` |
>
> So switch on `advisor_tool_result.content` type, not on the block type. Code that reads `.text` unconditionally gets nothing back from an advisor such as Claude Opus 5.6, because the payload is under `encrypted_content` instead - and you cannot read it, only replay it.

Call via `client.beta.messages.create(...)` with `betas=["advisor-tool-2026-03-01"]` (or the `anthropic-beta: advisor-tool-2026-03-01` header). In multi-turn conversations, append the full `response.content` - including any `advisor_tool_result` blocks - back to `messages` on the next turn. You can remove the advisor tool from `tools` on a later turn while the history still contains `advisor_tool_result` blocks: those blocks cause no error (keep sending the `advisor-tool-2026-03-01` beta header so they are accepted), and the model cannot call the advisor on that turn. Two things can still return a 400. While an advisor call is pending (after `pause_turn`, or `tool_use` in the same turn), a request without the tool returns a 400. And removing the tool, or changing its `model` or `caching`, is an edit to `tools` that invalidates the thinking blocks already in the history: where the history-editing check is enforced (on Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 and Claude Mythos 5.2, every account), that request returns a 400 unless `thinking.block_binding.prefix_mismatch_behavior` is `"drop_block"` (beta `thinking-binding-controls-2026-08-01`) on it and on every later request. So set `caching` once, and change or remove the advisor only in new conversations.

> **Advisor on Managed Agents:** CMA sessions support an advisor too, configured as the `advisor` member of the agent's `multiagent` block (`{"type": "enabled", "model": ...}`) rather than as a tool definition - no `max_uses`/`max_tokens`/`caching` options, and advice is delivered as thread events on the session's event stream rather than `advisor_tool_result` blocks. See `shared/managed-agents-multiagent.md` -> Advisor.
