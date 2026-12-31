# Tool Use Detail: Structured Outputs

Detail for `shared/tool-use-concepts.md`. Open when using JSON outputs or strict tool use: supported models, JSON Schema limits, SDK handling, latency/compatibility, and `schema_enforcement_failed`.

## Structured Outputs

Structured outputs hold Claude's responses to a specific JSON schema, so a response that finishes normally is valid and parseable. This is not a separate tool - it enhances the Messages API response format and/or tool parameter validation.

Two features are available:

- **JSON outputs** (`output_config.format`): Control Claude's response format
- **Strict tool use** (`strict: true`): Hold tool inputs to their schemas

**Supported models:** Claude Fable 5, Claude Mythos 5, Claude Fable 5.1, Claude Mythos 5.1, Claude Fable 5.2, Claude Mythos 5.2, Claude Opus 5.6, Claude Opus 5.5, Claude Opus 5, Claude Opus 4.8, Claude Sonnet 5.6, Claude Sonnet 5.5, Claude Sonnet 5, Claude Haiku 5.5, and Claude Haiku 4.5. Earlier models (Claude Opus 4.7, Claude Opus 4.6, Claude Sonnet 4.6, and Claude Opus 4.5) also support structured outputs. In a CMEK organization, structured outputs (strict tool use and JSON outputs) are not available for Claude Fable or Claude Mythos models: leave out `strict` and `output_config.format` there and validate the output in code.

> **Recommended:** Use `client.messages.parse()` which automatically validates responses against your schema. When using `messages.create()` directly, use `output_config: {format: {...}}`. The `output_format` convenience parameter is also accepted by some SDK methods (e.g., `.parse()`), but `output_config.format` is the canonical API-level parameter.

### JSON Schema Limitations

**Supported:**

- Basic types: object, array, string, integer, number, boolean, null
- `enum`, `const`, `anyOf`, `allOf`, `$ref`/`$defs`
- String formats: `date-time`, `time`, `date`, `duration`, `email`, `hostname`, `uri`, `ipv4`, `ipv6`, `uuid`
- `additionalProperties: false` (required for all objects)

**Not supported:**

- Recursive schemas
- Numerical constraints (`minimum`, `maximum`, `multipleOf`)
- String constraints (`minLength`, `maxLength`)
- Complex array constraints
- `additionalProperties` set to anything other than `false`

The Python and TypeScript SDKs automatically handle unsupported constraints by removing them from the schema sent to the API and validating them client-side. This applies to Pydantic models and Zod schemas; a raw schema in `output_config` is sent unchanged. The SDKs send a dictionary field (`dict[str, float]`, `z.record()`) as an object with no keys, so it **comes back as `{}` with no error**. List its keys, or use an array of `{key, value}` items.

On Claude Opus 5.6 and Claude Sonnet 5.6, a keyword that isn't part of JSON Schema, such as OpenAPI's `nullable` or a custom `x-order`, returns a 400. Write `"type": ["string", "null"]` in place of `nullable` (`anyOf` with `{"type": "null"}` next to `enum`, `const` or `allOf`). Such keywords can also come from Pydantic's `json_schema_extra`, Zod's `.meta()` or an MCP server's schema, and the SDKs leave them in strict tools and raw schemas. A request to these models can have up to 256 strict tools.

### Important Notes

- **First request latency**: New schemas incur a one-time compilation cost. Subsequent requests with the same schema use a 24-hour cache. Claude Opus 5.6 and Claude Sonnet 5.6 can compile the same JSON output schema again on a later request, and compiling often can return a 429 or 529 (`shared/error-codes.md`).
- **Refusals**: If Claude refuses for safety reasons (`stop_reason: "refusal"`), the output may not match your schema.
- **Token limits**: If `stop_reason: "max_tokens"`, output may be incomplete. Increase `max_tokens`.
- **Incompatible with**: Citations (returns 400 error), message prefilling. On Claude Opus 5.6 and Claude Sonnet 5.6, web search works, but the JSON carries no citations.
- **Works with**: Batches API, streaming, token counting, extended thinking.

### When output doesn't match the schema

On Claude Opus 5.6 and Claude Sonnet 5.6, if the output never matches the schema, the response is a billed **200 with `stop_reason: "schema_enforcement_failed"`** (`succeeded` in a batch), and the SDKs don't retry it or raise an API error.

- **Discard that response.** `content` can be empty, the JSON can be cut short, and tool calls in it must not run. Sending the request again (on a message thread, as a new thread) can succeed, though server tools can then run again. If it fails again, check that the prompt and the schema ask for the same keys and values.
- **On Amazon Bedrock it is a 400 instead,** or an `error` event on a stream. On a message thread, a stream that has already sent part of the tool call also ends with that event. The request is valid, so discard the output and treat it like the stop reason.
- **Check `stop_reason` before parsing.** At `end_turn`, read the JSON from the **last** `text` block, and read values by key, since their order can vary. In Python and TypeScript, `messages.parse()` raises an error on cut-short JSON, and `parsed_output` is null when `content` is empty. It reads the first `text` block, so with server tools call `messages.create()` instead.
- **Run tools only when `stop_reason` is `tool_use`,** and on a stream only after `message_stop`. A stream helper's final message can end with a `tool_use` block whose input is incomplete. Older SDK tool runners can run that call, so update the SDK; `generate_tool_call_response()` / `generateToolResponse()` runs it in current releases too, as does adding the turn with `pushMessages()` or `setMessagesParams()`. With `run_tools_eagerly` / `runToolsEagerly`, a complete call can run before the stop. A successful response can also hold fewer calls than Claude made.
- **Leave room in `max_tokens` and idle timeouts.** Output that isn't returned can count toward the limit, so allow about twice the expected output. Structured outputs stream in larger pieces, and during a long pause pings can be 30 seconds apart.
- **Give every reply a place in the schema.** Allow `null` wherever the prompt allows a missing value. Resending rarely helps when the input lacks a required value or is a case the schema can't express, so log such a request or pass it to a person.
