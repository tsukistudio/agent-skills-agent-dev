# OpenTelemetry — Reading Traces, Counting Tokens, and Span Reference

Detail for `shared/opentelemetry.md`. Open this file when interpreting a Messages or Managed Agents trace, grouping a session's spans, summing token usage without double-counting, or looking up a span's name, kind, parent, children, or attributes. For attributes of one particular span, fetch the Span reference page in `shared/live-sources.md` -> OpenTelemetry, as the last section says.

## Reading a trace

**A Messages API request.** Under the API span of a create-message request the API adds one `anthropic.model_request` span per model request, one tool span per server tool or MCP connector tool it runs, and one `anthropic.compaction` span per compaction. With a tool runner in the SDK, the tree looks like this (indentation = parent/child):

```
answer_question                               your span
  anthropic.messages.tool_runner              SDK, INTERNAL
    anthropic.messages.create                 SDK, CLIENT   (request 1)
      anthropic.messages.create               API, SERVER
        anthropic.model_request               API
        anthropic.tool_use web_search         API (server tool)
        anthropic.model_request               API  -> model asks for get_weather
    anthropic.custom_tool_use get_weather     SDK (the runner runs your tool)
    anthropic.messages.create                 SDK, CLIENT   (request 2, with the tool result)
      anthropic.messages.create               API, SERVER
        anthropic.model_request               API  -> final answer
```

With Full content, the server `anthropic.messages.create` span has the system prompt in `gen_ai.system_instructions`, the request messages in `gen_ai.input.messages`, and the response in `gen_ai.output.messages`.

**A request inside a Message Batch.** Its API `anthropic.messages.create` span has no parent and no `user.id`; find a batch's spans by `anthropic.message.batch.id`. A request the API processes more than once can have a span for each attempt, so read its outcome from the batch's results. A large batch can send many spans, which with Full content include the prompts and replies. To turn them off for a batch, send its create request with the sampled flag off in `traceparent`.

**A Managed Agents session.** A session has a span for each Sessions API request and an `anthropic.session.turn` span for each agent turn. A turn that a request starts is a child of that request's span. A turn contains a span for each model request, each tool the API runs, each outcome-evaluation iteration, and each turn it starts on another thread.

```
POST /chat                                    your span
  anthropic.sessions.events.stream            SDK, CLIENT (session tool runner)
  anthropic.sessions.events.list              SDK, CLIENT
  anthropic.sessions.events.send              SDK, CLIENT   (the user's message)
    anthropic.sessions.events.send            API, SERVER
      anthropic.session.turn                  API  (ends with stop reason requires_action)
        anthropic.model_request               API
        anthropic.tool_use bash               API
        anthropic.session.turn                API  (a turn on another thread)
  anthropic.custom_tool_use list_issues       SDK (the runner runs your custom tool)
  anthropic.sessions.events.send              SDK, CLIENT   (the tool result)
    anthropic.sessions.events.send            API, SERVER
      anthropic.session.turn                  API  (second turn)
```

**A session's spans can be spread over several traces** (a later request sent from a new root trace; a turn with no parent, such as one that starts because a workflow run ended). Group by ID instead of by trace:

- **One thread:** group by `gen_ai.conversation.id` (the session thread ID) and sort by start time to read it as a transcript.
- **A whole session, all threads:** group by `anthropic.session.id`, across traces.

With Full content: a turn's content is on its turn span - the system prompt in `gen_ai.system_instructions` (on a thread's **first** turn span only), the input in `gen_ai.input.messages` (user messages and tool results, `system.message` events, messages from other threads), the output in `gen_ai.output.messages` (the agent's messages, tool uses, tool results). A tool use's arguments are in `gen_ai.tool.call.arguments` and its result in `anthropic.tool_result.content` on the tool span.

## Counting tokens from spans

Usage attributes repeat on more than one level, and a request can have both an SDK span and an API span. **Sum one source per request, and only these spans:**

| Source | Sum | Compaction |
|---|---|---|
| SDK spans | the `anthropic.messages.create` spans | add the span's `anthropic.usage.compaction.input_tokens` and `anthropic.usage.compaction.output_tokens` - the `gen_ai.usage.*` attributes exclude compaction |
| API spans of a Messages API request | every `anthropic.model_request` span under the request's span, at any depth; do **not** also add the request's span, such as `anthropic.messages.create`, which repeats their tokens | add the `anthropic.compaction` spans that have usage attributes; do **not** also add the `anthropic.usage.compaction.*` attributes of `anthropic.messages.create` (same tokens) |
| API spans of a Managed Agents session | the `anthropic.model_request` and `anthropic.session.outcome_evaluation` spans | - |

- When a request has both an SDK and an API span, use the API spans. Both are named `anthropic.messages.create`: the SDK span is kind `CLIENT`, its child the API span is `SERVER`.
- `gen_ai.usage.input_tokens` **already includes** cache reads and cache writes. Do not add the cache attributes to it. (This differs from the Messages API response, where `usage.input_tokens` excludes them - `shared/prompt-caching.md`.)
- If a fallback model served a request, the SDK span has the usage of only the model that served the response.
- Spans can arrive more than once; count each once by trace ID plus span ID if the backend doesn't dedupe.
- `anthropic.message.count_tokens.input_tokens` (on the SDK's `anthropic.messages.count_tokens` span) is a count, not usage - leave it out of sums.
- `anthropic.session.turn` and `anthropic.messages.tool_runner` carry no usage attributes; read usage from the spans under them.

## Span reference

### Names, kinds, status

| Property | SDK spans | API spans |
|---|---|---|
| `service.name` | the application's `service.name` | `claude-platform` |
| Instrumentation scope | `com.anthropic.sdk.<language>` or `com.anthropic.sdk.cli`, plus `.<platform>` on a cloud platform's client | `com.anthropic.claude-platform` |
| Span kind | `CLIENT` for a request's span, `INTERNAL` otherwise | `SERVER` for a request's span; for the others, see "Spans" below |

- **Request spans** are named after the API method: `anthropic.` plus the method's path, with dots and without `beta`. `client.beta.sessions.events.send()` -> `anthropic.sessions.events.send`; `client.models.list()` -> `anthropic.models.list`.
- **Tool spans** are a fixed prefix, a space, and the tool name: `anthropic.tool_use bash`.
- **Status:** `OK` - the step completed; `ERROR` - it failed; unset - it stopped without completing or failing, for example because the application cancelled it (closed a stream early, stopped a runner, sent `user.interrupt`). The SDK span of a stream that never completes, such as `anthropic.sessions.events.stream`, therefore has status unset or `ERROR`.

### Attributes on every span

| Attribute | SDK spans | API spans |
|---|---|---|
| `gen_ai.provider.name` | `anthropic`; `aws.bedrock` on the Amazon Bedrock clients (Mantle included); `gcp.vertex_ai` on the Vertex AI clients | `anthropic` |
| `anthropic.organization.id` | request spans only, from the `anthropic-organization-id` response header | the organization's ID |
| `anthropic.workspace.id` | request spans only, from the `anthropic-workspace-id` response header | the workspace the work runs in; absent on `anthropic.test` |
| `anthropic.request.id` | request spans only, from the `request-id` response header - the same value as on the API span | request spans only |

In a Managed Agents session, spans also have `anthropic.session.id` (absent on `anthropic.sessions.list`) and `gen_ai.conversation.id` (the session thread ID, unless the SDK's `conversation_id` option overrides it; absent on the API's request spans).

### Token usage attributes

On the Messages API, a compaction's usage is on its `anthropic.compaction` span or on the `anthropic.model_request` span under it, never on both. The other spans with these attributes include `anthropic.messages.create`, `anthropic.model_request` and `anthropic.session.outcome_evaluation` (the last has only the first two rows):

| Attribute | Meaning |
|---|---|
| `gen_ai.usage.input_tokens` | Input tokens, cache reads and writes **included** |
| `gen_ai.usage.output_tokens` | Output tokens |
| `gen_ai.usage.cache_write.input_tokens` | Tokens written to the prompt cache |
| `gen_ai.usage.cache_read.input_tokens` | Tokens read from the prompt cache |
| `anthropic.usage.cache_creation.ephemeral_5m_input_tokens` / `..._1h_input_tokens` | Tokens written to the 5-minute / 1-hour cache. Messages API spans only; on an SDK span of a stream, only those written before the first output token |

### Spans

The API adds spans over time. For a span or child that isn't listed here, fetch the Span reference page in `shared/live-sources.md` -> OpenTelemetry.

| Span | Source | Kind | Parent | Children |
|---|---|---|---|---|
| `anthropic.messages.create` | SDK and API | `CLIENT` / `SERVER` | SDK: the application's current span. API: the span in `traceparent` (the SDK span, when the SDK sent the request); none without the header | SDK: the API span. API: `anthropic.model_request`, tool spans, `anthropic.compaction` |
| `anthropic.messages.count_tokens` | SDK | `CLIENT` | the current span | none |
| `anthropic.messages.tool_runner` | SDK | `INTERNAL` | current span | each request's `anthropic.messages.create` and each tool span the runner runs |
| `anthropic.messages.batches.<method>` | SDK | `CLIENT` | the current span | none |
| `anthropic.test` | API (destination tests) | `INTERNAL` | none | none |
| `anthropic.model_request` | API (Messages and Managed Agents) | `INTERNAL` | the span of the step that makes the request, such as `anthropic.messages.create` or `anthropic.session.turn` | none |
| `anthropic.compaction` | API | `INTERNAL` | on the Messages API, `anthropic.messages.create` | none, or the compaction's `anthropic.model_request` spans |
| `anthropic.tool_use <tool>` | API: a server tool (Messages) or an agent-toolset tool (Managed Agents). SDK environment worker in a self-hosted sandbox | `INTERNAL` | API: the request or turn span; for a tool called from code another tool runs (code execution), that tool's span. SDK: the current span (`anthropic.environment.work` in the environment worker) | API: tool spans for tools used from the code it runs. SDK: spans the tool's code starts |
| `anthropic.mcp_tool_use <tool>` | API: MCP connector / Managed Agents MCP tools. SDK: tools from an MCP helper that a tool runner runs | `INTERNAL` | API: as above. SDK: the current span (`anthropic.messages.tool_runner` in the Messages tool runner) | API: as above. SDK: spans the tool's code starts |
| `anthropic.custom_tool_use <tool>` | SDK only: a tool the application defines and a tool runner runs | `INTERNAL` | the current span (`anthropic.messages.tool_runner` in the Messages tool runner) | spans the tool's code starts |
| `anthropic.sessions.<method>` | SDK and API | `CLIENT` / `SERVER` | as `anthropic.messages.create` | SDK: the API span. API: none, except the three below |
| `anthropic.sessions.create` | SDK and API | `CLIENT` / `SERVER` | as above | API: the first turn's span, when the request has non-empty `initial_events` |
| `anthropic.sessions.events.send` | SDK and API | `CLIENT` / `SERVER` | as above | API: the turn span of each turn the events start |
| `anthropic.sessions.update` | SDK and API | `CLIENT` / `SERVER` | as above | API: the turn span of each turn that resumes because the request raises or removes the session budget |
| `anthropic.session.turn` | API (Managed Agents) | `INTERNAL` | the request span that started it (create, events.send, update); the calling agent's turn span for a turn on another thread; the turn span that produced the reply, for a turn started by another thread's reply; **none** for any other turn, such as one after a workflow run ends | `anthropic.model_request`, tool spans, other threads' turn spans, `anthropic.session.outcome_evaluation` |
| `anthropic.session.outcome_evaluation` | API (Managed Agents) | `INTERNAL` | the turn span that started the iteration | none |
| `anthropic.environment.work` | The `ant` CLI and the Python, TypeScript and Go SDKs (self-hosted sandbox) | `INTERNAL` | the current span when the worker or poller gets the work item; a root span in `ant beta:worker poll` | the worker's request spans and tool spans for that work item |
| `anthropic.<resources>.<method>` | SDK only: every other method that sends a request (`anthropic.models.list`, `anthropic.files.upload`, ...); each later page of a list is its own span | `CLIENT` | current span | none |

**The API emits no tool span when:** the application runs the tool (a custom tool - the SDK tool runner emits the span instead); the tool runs in a self-hosted sandbox (the SDK worker emits it); the agent uses a multiagent tool or the advisor tool; or the tool use was denied (by the `auto` permission policy or by a `user.tool_confirmation` event). The session tool runner exists only in the Python, TypeScript and Go SDKs. A turn usually starts when its thread enters `running` and ends when the thread leaves it, but one period of `running` can have several turns. Requests the platform sends on a user's behalf (a message sent in the Console, a session a scheduled deployment starts) also get `anthropic.sessions.<method>` spans, each in a new trace. A fallback model serving a request doesn't add a second `anthropic.messages.create` span.

### Attributes of one span

To find the attributes of a particular span (request parameters on `anthropic.messages.create`, tool span fields, turn and outcome-evaluation attributes, the HTTP and URL attributes of SDK request spans), or how each content block type appears in `gen_ai.input.messages` and `gen_ai.output.messages`, fetch the Span reference page in `shared/live-sources.md` -> OpenTelemetry and look for that span.
