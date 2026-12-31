# Tool Use Concepts

Conceptual foundations of tool use with the Claude API. Language code: `python/`, `typescript/`, etc. Which tools to expose, long-running-agent context, caching: `agent-design.md`. Feature-specific detail lives in the files at the end; open the matching one before implementing that feature.

## User-defined tools

With the Tool Runner (beta), schemas are generated from function signatures (Python), Zod schemas (TypeScript), annotated classes (Java), `jsonschema` struct tags (Go), or `BaseTool` subclasses (Ruby). The raw JSON below is for the manual approach — including PHP's `BetaRunnableTool`, which wraps a run closure around a hand-written schema — or SDKs without tool runner support. Each tool requires a name, description, and JSON Schema for its inputs:

```json
{
  "name": "get_weather",
  "description": "Get current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {"type": "string", "description": "City and state, e.g., San Francisco, CA"},
      "unit": {"type": "string", "enum": ["celsius", "fahrenheit"], "description": "Temperature unit"}
    },
    "required": ["location"]
  }
}
```

- Use clear, descriptive names (`get_weather`, `search_database`, `send_email`); `get_current_weather` beats `weather`.
- Write detailed descriptions and be **prescriptive about *when* to call the tool**, not just what it does (e.g. "Call this when the user asks about current prices or recent events"). Claude relies heavily on descriptions, and on recent Opus models, which reach for tools more conservatively, trigger conditions give measurable lift in should-call rate.
- Describe each property; use `enum` for fixed value sets.
- Mark only truly required parameters in `required`; make others optional with defaults.
- Keep the tool set focused — too many tools can confuse the model — and test that Claude uses tools correctly in various scenarios. For discovery from a large library, see Tool Search below.

`input_examples` on a tool definition shows optional-parameter, format, and nesting usage (plain field, no beta; not for server tools or computer/browser toolsets; ~100–200 prompt tokens each). Validate examples yourself — the API does not always 400 on invalid ones. Shape: `../tool-use-server-tools-detail.md`.

### Eager input streaming (streamed requests with client tools)

By default the API buffers and validates each tool-input parameter before emitting any `input_json_delta` for it, so a large parameter (file body, code block, document) is a long silent gap on the stream. **Default rule: when a request is streamed and defines user-defined tools, set `eager_input_streaming: true` on each of those tools.** Do not set it on non-streaming requests (ignored), on server tools (not a valid field there), or when the client cannot handle invalid JSON. Eager mode gives up server validation/coercion, so validate the parsed input against the schema before running the tool and run tools only when `stop_reason == "tool_use"` (see Stop reasons). Per-SDK syntax, the tolerant-partial-JSON failure modes, SDK exception handling, error-result shape, and platform/proxy availability: `../tool-use-eager-streaming-and-runner-detail.md`.

### Tool choice

| Value | Behavior |
|---|---|
| `{"type": "auto"}` | Claude decides whether to use tools (default) |
| `{"type": "any"}` | Claude must use at least one tool |
| `{"type": "tool", "name": "..."}` | Claude must use the specified tool |
| `{"type": "none"}` | Claude cannot use tools |

Any value can add `"disable_parallel_tool_use": true` to allow at most one tool per response; by default Claude may request several.

**Claude Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Sonnet 5.6, and Sonnet 5.5 reject forced tool use:** `any` and `tool` return a 400 (`tool_choice: type "tool" and "any" are not supported for this model.`, on `count_tokens` and Batches too). It is model-specific — Claude Fable 5 and Opus 5 accept them. On those models use `auto`, state the expectation in the prompt ("Use the get_weather tool to answer"), check that a call was made and retry if it wasn't, and use `strict: true` to keep arguments schema-valid when `stop_reason` is `tool_use`, or structured outputs (`output_config.format`) when the forced call only existed to extract JSON. `auto` and `none` are unaffected; `disable_parallel_tool_use` with `auto` still means at most one call, but the "exactly one" combination with `any`/`tool` is gone. Combining `any` with `strict: true` applies only on models that support forced tool use. See `shared/model-migration.md` → Migrating to Claude Fable 5.1 from Claude Fable 5.

## Tool Runner vs manual loop

**Default to the SDK tool runner** for any custom-tool agent on the Messages API. It calls the API, executes your tool functions, feeds results back, and repeats until Claude stops calling tools. Available (beta) in Python, TypeScript, Java, Go, Ruby, PHP, and C#; in Rust, use the manual loop. Those seven SDKs also turn an MCP server's tools into runner tools, so don't write that bridge — see `{lang}/claude-api/tool-use.md`.

The runner is not a black box: each iteration yields the assistant message *before* tools run, covering error interception, result modification, per-turn retries, `max_iterations`, streaming, and compaction. It does not require Zod/Pydantic, and the last yielded message is the final response (most SDKs also offer a one-shot run-to-completion).

Use the **manual loop** for human-in-the-loop approval, custom logging, conditional execution, control the runner does not expose, or to avoid the beta dependency. **Async tools** (slow call answered right away with `status: "running"`) also need it, built from `shared/async-tools.md`; that loop doesn't stop at `end_turn` while a call runs. On the runner, gate inside the run function (return "user declined") — in Python/C# the function still runs after a loop take-over, and Go has no take-over.

> **Security:** the runner executes tool functions automatically whenever Claude requests them. For tools with side effects (sending emails, modifying databases, financial transactions), validate inputs and gate destructive operations behind human approval — inline in the manual loop, or inside the run function on the runner.

Per-SDK take-over methods and whether they stop the function, compaction betas/versions, and async-tools/preserved-thinking edit hazards: `../tool-use-eager-streaming-and-runner-detail.md`.

### Handling tool results and stop reasons

When Claude uses a tool, the response contains a `tool_use` block: execute the tool, send the result back in a `tool_result` message with the matching `tool_use_id`, and continue. Handle all calls from one response before continuing, sending all results in a single `user` message (with async tools, a slow call's result in that message is a running result and its outcome follows later). On tool failure set `"is_error": true` with an informative message; Claude will typically try a different approach or ask for clarification. Always validate tool inputs before execution and return informative errors so Claude can adapt.

Run tools **only when `stop_reason == "tool_use"`**. Any other stop can cut a `tool_use` off mid-input, and a truncated input usually parses as a valid partial object. On `max_tokens`, retry with a higher `max_tokens`; on `model_context_window_exceeded`, shorten the conversation; on `refusal`, stop; `schema_enforcement_failed` (below) likewise means discard. On `pause_turn`, continue the turn without running any tools.

**Server-side tools and `pause_turn`:** when the server-side sampling loop (code execution, web search, etc.) reaches its iteration limit, the response has `stop_reason: "pause_turn"`. Append the response to `messages` as an assistant message, unchanged, and make another request — the server resumes automatically; do NOT add a user message like "Continue." Keep every paused response: a later response can open with the result of an earlier tool call, and the API 400s if that call is missing. Cap resumes to prevent infinite loops. In a manual loop, once a response has a `container`, send the last `container.id` received as `container` on every later request (keep the ID even if a later response has none; with Skills, `container={"id": <id>, "skills": [...]}`), or the resumed turn runs in a new container and earlier files are gone. The Python and TypeScript runners resume `pause_turn` themselves from `anthropic` 1.1.0 and `@anthropic-ai/sdk` 0.121.0; earlier releases end silently on a paused turn. Resume code and version details: `../tool-use-eager-streaming-and-runner-detail.md`. Full guide: `https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons`.

## Server-side tools

Server-side tools run on Anthropic's infrastructure: include the definition and Claude handles the rest; you execute nothing client-side.

- **Code execution** — `{"type": "code_execution_20260120", "name": "code_execution"}`, no schema. Isolated container (1 CPU, 5 GiB RAM, 5 GiB disk), no internet, Python 3.11 with data-science libraries pre-installed, no runtime installs. Containers persist 30 days; extract `container.id` and pass it back to maintain state (files, and Python variables with programmatic tool calling). Free with web search/fetch; otherwise $0.05/hour after 1,550 free hours/month per organization. Claude gains `bash_code_execution` and `text_editor_code_execution`. Sanitize downloaded filenames with `os.path.basename()` / `path.basename()` and write to a dedicated output directory (path traversal). Libraries, upload file types, and response block types: `../tool-use-server-tools-detail.md`.
- **Web search / web fetch** — `{"type": "web_search_20260318", "name": "web_search"}` and `{"type": "web_fetch_20260318", "name": "web_fetch"}`. Versions `web_search_20260209` / `web_fetch_20260209` and later (Claude 4.6 and later, Fable and Mythos included) support **dynamic filtering**: Claude writes and executes code to filter results before they reach the context window, automatically, with no separate `code_execution` declaration or beta header. `web_fetch_20260309` and later accept `use_cache: false` to bypass the fetch cache — only when the user asks for fresh content or the page changes quickly. Without dynamic filtering, `web_search_20250305` is also available. If you also need code execution for your own purposes, include `code_execution_20260120` or later alongside web tools dated `_20260209` or later; older code-execution versions are rejected alongside them.
- **Programmatic tool calling** — chained calls run as a script in the code-execution container; results return to the code, not Claude's context, only final output returns. Use for many chained calls or large intermediates to filter. Docs: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling`.
- **Tool search** — Claude discovers tools from a large library without loading all definitions; discovered schemas are appended, preserving the prompt cache (`agent-design.md` § Caching for Agents). Use when many tools exist but few fit each request. Docs: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool`.
- **Advisor (beta)** — a faster, lower-cost executor (the request `model`) consults a higher-intelligence advisor (the tool's `model`) mid-generation for planning: `{"type": "advisor_20260301", "name": "advisor", "model": "claude-opus-5-6"}` via `client.beta.messages.create(...)` with `betas=["advisor-tool-2026-03-01"]`. The advisor must be at least as capable as the executor or the request 400s; append the full `response.content`, including `advisor_tool_result` blocks, on the next turn, and switch on the result's `content` type — encrypted `advisor_redacted_result` payloads cannot be read, only replayed. Set `caching` once and change or remove the advisor only in new conversations (tools edits can invalidate thinking blocks). Valid executor/advisor pairs, `max_uses`/`max_tokens`/`caching`, payload union, removal rules, and the Managed Agents form: `../tool-use-mid-conversation-and-advisor-detail.md`. Availability: `shared/platform-availability.md`.

### Agent Skills (Messages API)

Skills package instructions/files Claude loads when relevant (`pptx`, `xlsx`, `pdf`, `docx`). On the Messages API (not Managed Agents), each request uses `client.messages.create(...)` with no beta header, `container={"skills": [{"type": "anthropic", "skill_id": "<id>", "version": "latest"}]}`, and `tools=[{"type": "code_execution_20260521", "name": "code_execution"}]`. Download generated files by the response's file IDs via the Files API; list skills via `GET /v1/skills`. Availability: `shared/platform-availability.md`.

### MCP connector (beta)

Claude calls tools on a remote MCP server directly from the Messages API; Anthropic makes the connection server-side. Requires beta `mcp-client-2025-11-20` on `client.beta.messages.create(...)`. Two parameters are required together: `mcp_servers` (`[{"type": "url", "url": ..., "name": ..., "authorization_token": <optional>}]`) and `tools` containing an `mcp_toolset` entry whose `mcp_server_name` matches a server `name`. Every server must be referenced by exactly one toolset; omitting it is a validation error. Keep names short, ASCII letters/digits/hyphens/underscores only (others can 400 on Claude Opus 5.6 and Sonnet 5.6). In multi-turn code, pin the tool list — on Opus 5.6, Sonnet 5.6, Fable 5.2, and Mythos 5.2 a change to a server's tools can 400 the next request. Pinning beta, `mcp_tool_listing` replay, Go constant, and `default_config`/`configs`: `../tool-use-server-tools-detail.md`. Availability: `shared/platform-availability.md`.

### Mid-conversation tool changes (beta)

Normally `tools` is fixed for a conversation — editing it invalidates the prompt cache. This beta adds/removes tools between turns (`tool_addition`/`tool_removal` blocks on a `system` message) while the cached prefix survives. Tools added by reference must be declared in `tools[]`, with `"defer_loading": true` if hidden. This is *control* (your app decides); tool search is *discovery* (Claude decides). Beta headers, supported models, block shapes/placement, redefining a tool by value, and thinking-block invalidation: `../tool-use-mid-conversation-and-advisor-detail.md`.

### Context editing

Context editing prunes stale tool results/thinking (removed, not summarized as in compaction). Beta `context-management-2025-06-27` on `client.beta.messages.*`, via `context_management.edits`: `clear_tool_uses_20250919` or `clear_thinking_20251015` — not the compaction types. Opus 5.6/Sonnet 5.6 get no warning before clearing, so test memory-saving or use `exclude_tools`. Docs: `https://platform.claude.com/docs/en/build-with-claude/context-editing`.

## Client-side tools

Client-side tools are executed by your application; Anthropic hosts no sandbox for them, so any sandbox (container, VM, restricted user) is yours to provide.

- **Computer use** — Claude drives a desktop your application runs, sandboxed with minimal privileges; Anthropic does not host it or retain the data. Current form: GA `{"type": "computer_toolset_20260801"}` (no `name`/dimensions); each `tool_result` echoes `"toolset_name": "computer"`. Python/TypeScript: start with the SDK computer toolset class (beta). Earlier `computer_20251124` is rejected on several current models/platforms and can't share a request with the toolset — check `../tool-use-client-tools-detail.md` before choosing.
- **Browser use** — Claude drives a browser your application runs: `{"type": "browser_toolset_20260801"}`, no `name`, no beta; not in Managed Agents. Run calls in order, one `tool_result` per call echoing `"toolset_name": "browser"`, answer every call. `javascript_exec`/`file_upload`/`read_console`/`read_network` are off by default — enable only implemented, needed ones; `javascript_exec` only in credential-free sessions. Failure rules: `../tool-use-client-tools-detail.md`.
- **Memory** — cross-conversation `/memories` directory you control (`view`/`create`/`str_replace`/`insert`/`delete`/`rename`); Python/TypeScript/Java/C# helpers exist. Never store secrets; handle PII per GDPR/CCPA; multi-user systems need per-user directories/auth (reference implementations have no access control). Docs: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md`.
- **Bash and text editor** — Anthropic-defined, schema-less, declared by `type`+`name` only (`bash_20250124`/`bash`; `text_editor_20250728`/`str_replace_based_edit_tool`); no `input_schema`, and a custom tool named `"bash"` has no built-in behavior. You execute locally and maintain session/filesystem. Commands/paths are untrusted: bash isolated with executable allowlist (reject shell operators), timeouts, limits, logging; editor paths confined to a project root after canonical resolution, never opened raw. Declarations/inputs: `../tool-use-client-tools-detail.md`.

## Structured outputs

Structured outputs hold responses to a JSON schema so a normally finished response is valid and parseable. It is not a separate tool: **JSON outputs** (`output_config.format`) control the response format, and **strict tool use** (`strict: true`) holds tool inputs to their schemas. Prefer `client.messages.parse()`, which validates against your schema; with `messages.create()` use `output_config: {format: {...}}` (`output_format` is a convenience parameter on some SDK methods; `output_config.format` is canonical).

Check `stop_reason` before parsing: refusals may not match the schema, `max_tokens` may truncate, and on Claude Opus 5.6 / Sonnet 5.6 output that never matches returns a billed 200 with `stop_reason: "schema_enforcement_failed"` — discard that response and do not run tool calls in it. Incompatible with citations (400) and message prefilling; works with Batches, streaming, token counting, and extended thinking. Supported models (including the CMEK Fable/Mythos exclusion), JSON Schema supported/unsupported keywords, SDK constraint handling and the silent-`{}` dictionary trap, schema-compilation latency, and full `schema_enforcement_failed` handling: `../tool-use-structured-outputs-detail.md`.

For detailed tool use documentation: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview`.

## Detail Files

- `../tool-use-eager-streaming-and-runner-detail.md` — eager input streaming syntax/validation/exceptions/availability; tool-runner hooks, per-SDK take-over table, compaction, async-tool and preserved-thinking hazards; `pause_turn` resume code and runner versions. Open before implementing streamed client tools, runner gating/compaction, a manual loop, or pause/container resumption.
- `../tool-use-server-tools-detail.md` — code-execution libraries, upload types, and response blocks; web dynamic filtering; programmatic tool calling; tool search; Agent Skills; MCP connector pinning/options; `input_examples`; context editing. Open before using any of those features.
- `../tool-use-mid-conversation-and-advisor-detail.md` — mid-conversation tool-change betas, models, block shapes, and redefinition rules; advisor options, valid executor/advisor pairs, payload shapes, and removal/replay rules. Open before changing tools mid-conversation or configuring the advisor.
- `../tool-use-client-tools-detail.md` — computer-use toolset vs `computer_20251124` model/platform restrictions; browser-use execution/failure rules; memory tool; bash/text-editor declarations, inputs, and executor security. Open before implementing any client-side tool.
- `../tool-use-structured-outputs-detail.md` — structured-output models, JSON Schema limits, SDK handling, latency/compatibility notes, and `schema_enforcement_failed` handling. Open before using JSON outputs or strict tool use.
