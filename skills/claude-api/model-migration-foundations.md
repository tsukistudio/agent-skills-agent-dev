# Model migration — foundations

Detail file for `shared/model-migration.md` — read that first (Step 0, Step 1, and its Detail Files routing, which resolves the `§` cross-references below to their detail files). Per-SDK syntax, before-you-migrate, destination/retired/deprecated models, model-ID rename incl. Amazon Bedrock and Claude Platform on AWS.

## Per-SDK Syntax Reference

Code examples in this guide are Python. **The same fields exist in every official Anthropic SDK** - all are generated from the same OpenAPI spec, so JSON field names map 1:1 with only case-convention differences. Use the rows below to translate the Python examples to the SDK you are migrating.

> **Verify type and method names against the SDK source before writing them into customer code.** Fetch the relevant repository from the SDK source-code table in `shared/live-sources.md` (one row per SDK) and confirm the exact symbol - particularly for typed SDKs (Go, Java, C#) where union/builder names can differ from the JSON shape. Do not guess type names that aren't in the table below or in `<lang>/claude-api/README.md`.


### `thinking` - `budget_tokens` -> adaptive

| SDK | Before | After |
|---|---|---|
| Python | `thinking={"type": "enabled", "budget_tokens": N}` | `thinking={"type": "adaptive"}` |
| TypeScript | `thinking: { type: 'enabled', budget_tokens: N }` | `thinking: { type: 'adaptive' }` |
| Go | `Thinking: anthropic.ThinkingConfigParamOfEnabled(N)` | `Thinking: anthropic.ThinkingConfigParamUnion{OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{}}` |
| Ruby | `thinking: { type: "enabled", budget_tokens: N }` | `thinking: { type: "adaptive" }` |
| Java | `.thinking(ThinkingConfigEnabled.builder().budgetTokens(N).build())` | `.thinking(ThinkingConfigAdaptive.builder().build())` |
| C# | `Thinking = new ThinkingConfigEnabled { BudgetTokens = N }` | `Thinking = new ThinkingConfigAdaptive()` |
| PHP | `thinking: ['type' => 'enabled', 'budget_tokens' => N]` | `thinking: ['type' => 'adaptive']` |

### Sampling parameters - `temperature` / `top_p` / `top_k`

(Remove the fields entirely on Opus 4.7 and later, Claude Sonnet 5 and later, Claude Haiku 5.5, and Fable/Mythos models; on earlier Claude 4.x keep at most one of `temperature` or `top_p`. On API version `2026-10-21`, remove all three on every model - `shared/api-version-migration.md`.)

| SDK | Field(s) to remove |
|---|---|
| Python | `temperature=...`, `top_p=...`, `top_k=...` |
| TypeScript | `temperature: ...`, `top_p: ...`, `top_k: ...` |
| Go | `Temperature: anthropic.Float(...)`, `TopP: anthropic.Float(...)`, `TopK: anthropic.Int(...)` |
| Ruby | `temperature: ...`, `top_p: ...`, `top_k: ...` |
| Java | `.temperature(...)`, `.topP(...)`, `.topK(...)` |
| C# | `Temperature = ...`, `TopP = ...`, `TopK = ...` |
| PHP | `temperature: ...`, `topP: ...`, `topK: ...` |

### Prefill replacement - structured outputs via `output_config.format`

| SDK | Remove (last assistant turn) | Add |
|---|---|---|
| Python | `{"role": "assistant", "content": "..."}` | `output_config={"format": {"type": "json_schema", "schema": SCHEMA}}` |
| TypeScript | `{ role: 'assistant', content: '...' }` | `output_config: { format: { type: 'json_schema', schema: SCHEMA } }` |
| Go | trailing `anthropic.NewAssistantMessage(...)` or `anthropic.MessageParam{OfAssistant: ...}` (v1: `anthropic.MessageParam{Role: "assistant", ...}`) | `OutputConfig: anthropic.OutputConfigParam{Format: anthropic.JSONOutputFormatParam{...}}` |
| Ruby | `{ role: "assistant", content: "..." }` | `output_config: { format: { type: "json_schema", schema: SCHEMA } }` |
| Java | trailing `Message.builder().role(ASSISTANT)...` | `.outputConfig(OutputConfig.builder().format(JsonOutputFormat.builder()...build()).build())` |
| C# | trailing `new AssistantMessageParam { ... }` | `OutputConfig = new OutputConfig { Format = new JsonOutputFormat { ... } }` |
| PHP | trailing `['role' => 'assistant', 'content' => '...']` | `outputConfig: ['format' => ['type' => 'json_schema', 'schema' => $SCHEMA]]` |

### `thinking.display` - opt back into summarized reasoning (introduced on Opus 4.7)

| SDK | Add |
|---|---|
| Python | `thinking={"type": "adaptive", "display": "summarized"}` |
| TypeScript | `thinking: { type: 'adaptive', display: 'summarized' }` |
| Go | `Thinking: anthropic.ThinkingConfigParamUnion{OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized}}` |
| Ruby | `thinking: { type: "adaptive", display: "summarized" }` (or `display_:` when constructing the model class directly) |
| Java | `.thinking(ThinkingConfigAdaptive.builder().display(ThinkingConfigAdaptive.Display.SUMMARIZED).build())` |
| C# | `Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized }` |
| PHP | `thinking: ['type' => 'adaptive', 'display' => 'summarized']` |

For any field not in these tables, the JSON key in the Python example translates directly: `snake_case` for Python/TypeScript/Ruby, `camelCase` named args for PHP, `PascalCase` struct fields for Go/C#, `camelCase` builder methods for Java, `snake_case` setters for Rust.

---

## Before You Migrate

This checklist is written for the 4.6 move; the items that name 4.6 apply when 4.6 is a layer on the way to a later target, and the rest (exact target ID, `output_format`, streaming above ~16K, testing one request first) apply to every migration.

1. **Confirm the target model ID.** Use only the exact strings from `shared/models.md` - do not append date suffixes to aliases (`claude-opus-4-6`, not `claude-opus-4-6-20251101`). Guessing an ID will 404.
2. **Check which features your code uses** with this checklist:
 - `thinking: {type: "enabled", budget_tokens: N}` -> migrate to adaptive thinking on Opus 4.6 / Sonnet 4.6 (still functional but deprecated)
 - Assistant-turn prefills (`messages` ending with `role: "assistant"`) -> must change on Opus 4.6 / Sonnet 4.6 (returns 400)
 - `output_format` parameter on `messages.create()` -> must change on all models (deprecated API-wide)
 - `max_tokens > ~16000` -> must stream on any model (above ~16K risks SDK HTTP timeouts). When streaming, every current model reaches 128K except Haiku 4.5, which caps at 64K
 - Beta headers `effort-2025-11-24`, `fine-grained-tool-streaming-2025-05-14`, `interleaved-thinking-2025-05-14` -> GA on 4.6, remove them and switch from `client.beta.messages.create` to `client.messages.create`
 - Moving Sonnet 4.5 -> Sonnet 4.6 with no `effort` set -> 4.6 defaults to `high`, which may change your latency/cost profile
 - System prompts with `CRITICAL`, `MUST`, `If in doubt, use X` language -> likely to overtrigger on 4.6 (see Prompt-Behavior Changes in `model-migration-4-6.md`)
 - Coming from 3.x / 4.0 / 4.1: also check sampling params (`temperature` + `top_p`), tool versions (`text_editor_20250728`), `refusal` + `model_context_window_exceeded` stop reasons, trailing-newline tool-param handling
3. **Test on a single request first.** Run one call against the new model, inspect the response, then roll out.

---

## Destination Models (recommended targets)

| If you're on...                         | Migrate to         | Why                                               |
| ------------------------------------- | ------------------ | ------------------------------------------------- |
| Claude Mythos Preview (`claude-mythos-preview`) | `claude-mythos-5-2` (verified organizations) or `claude-fable-5-2` (GA) | Same tokenizer family; remove `thinking` config and prefill - apply both Claude Fable 5.1 sections, then Migrating to Claude Fable 5.2 |
| Claude Fable 5.1 (`claude-fable-5-1`) | `claude-fable-5-2` | The current Fable. Lower price ($8 / $40 vs $10 / $50), same tokenizer and surface; four breaking changes (history-editing check on every account, models released earlier can't read its thinking blocks, `computer_20251124` rejected outside Amazon Bedrock, advisor pairing) - see Migrating to Claude Fable 5.2 |
| Claude Mythos 5.1 (`claude-mythos-5-1`) | `claude-mythos-5-2` | Same path as claude-fable-5-1 -> claude-fable-5-2; see § Claude Mythos 5.2 under Migrating to Claude Fable 5.2 |
| Claude Fable 5 (`claude-fable-5`) | `claude-fable-5-2` | Apply Migrating to Claude Fable 5.1 from Claude Fable 5 (forced `tool_choice` 400s, "preserved thinking"), then Migrating to Claude Fable 5.2 |
| Claude Mythos 5 (`claude-mythos-5`) | `claude-mythos-5-2` | Same path as claude-fable-5 -> claude-fable-5-2; see § Claude Mythos 5.1 under Migrating to Claude Fable 5.1 from Claude Fable 5, then § Claude Mythos 5.2 under Migrating to Claude Fable 5.2 |
| An Opus model, when the user asks for Fable or the most capable model | `claude-fable-5-2` | Costs more than Opus. See § Coming from an Opus model under Migrating to Claude Fable 5.2; for these callers that section overrides the Opus rows below and § Model-ID Rename Quick Reference |
| Claude Opus 5.5 (`claude-opus-5-5`) | `claude-opus-5-6` | The current Opus. Same prices and context window; requires 30-day data retention; four breaking changes (structured outputs can stop without matching, history-editing check on every account, model- and account-bound thinking blocks, no fast mode (unless the docs list it), 300K batch output or `computer_20251124` (even on Amazon Bedrock)) - see Migrating to Claude Opus 5.6 |
| Claude Opus 5 (`claude-opus-5`) | `claude-opus-5-6` | Lower price ($4 / $20 vs $5 / $25). Apply the Claude Opus 5.5 section (thinking can't be disabled, forced `tool_choice` 400s, preserved thinking, computer use via the toolset), then the Claude Opus 5.6 section |
| Opus 4.8                              | `claude-opus-5-6` | Apply the Claude Opus 5 section (thinking on by default, prompt re-tuning), then the Claude Opus 5.5 section, which replaces Claude Opus 5's thinking-disabled route and `computer_20251124`, then the Claude Opus 5.6 section |
| Opus 4.7                              | `claude-opus-5-6` | Apply the Opus 4.8 section (prompt re-tuning, no new breaking changes), then the Claude Opus 5, Claude Opus 5.5 and Claude Opus 5.6 sections |
| Opus 4.6                              | `claude-opus-5-6` | Apply the Opus 4.7 breaking changes, then 4.8 re-tuning, then the Claude Opus 5, Claude Opus 5.5 and Claude Opus 5.6 sections |
| Opus 4.0 / 4.1 / 4.5 / Opus 3         | `claude-opus-5-6` | Apply 4.6 -> 4.7 -> 4.8 -> Claude Opus 5 -> Claude Opus 5.5 -> Claude Opus 5.6 in order (adaptive thinking, drop sampling params, then re-tune), plus Additional Changes When Coming from 3.x / 4.0 / 4.1 in `model-migration-4-6.md` |
| Claude Sonnet 5.5 (`claude-sonnet-5-5`) | `claude-sonnet-5-6` | The current Sonnet. Same prices and context window; the Claude Opus 5.6 API changes, plus `between_tools` 400s, a Claude Sonnet 5.5 advisor 400s, and default effort `medium` - see Migrating to Claude Sonnet 5.6 |
| Claude Sonnet 5 (`claude-sonnet-5`) | `claude-sonnet-5-6` | Apply the Claude Sonnet 5.5 section (`disabled` thinking 400s, forced `tool_choice` 400s, preserved thinking, computer use via the toolset), then the Claude Sonnet 5.6 section, which replaces its `between_tools` route, advisor pairings and effort advice |
| Sonnet 4.6                            | `claude-sonnet-5-6` | Apply the Claude Sonnet 5 section (adaptive thinking on by default, new tokenizer), then the Claude Sonnet 5.5 section, which replaces its thinking-disabled route, forced `tool_choice` on Bedrock, `computer_20251124`, and effort advice, then the Claude Sonnet 5.6 section |
| Sonnet 4.0 / 4.5 / 3.7 / 3.5          | `claude-sonnet-5-6` | Apply the Sonnet 4.6 changes first, plus Additional Changes When Coming from 3.x / 4.0 / 4.1 in `model-migration-4-6.md`, then the Claude Sonnet 5, Claude Sonnet 5.5 and Claude Sonnet 5.6 sections |
| Claude Haiku 4.5 (`claude-haiku-4-5`) | `claude-haiku-5-5` | The current Haiku. 1M context and 128K output, adaptive thinking with `effort`; five breaking changes (`budget_tokens` 400s, non-default sampling parameters 400, prefill 400, computer use via the toolset on the Claude API and Google Cloud, preserved thinking's history-editing check) and a newer tokenizer - see Migrating to Claude Haiku 5.5 |
| Haiku 3 / 3.5                         | `claude-haiku-5-5` | Apply the 3.x changes (Additional Changes When Coming from 3.x / 4.0 / 4.1 -> 4.6), then the Claude Haiku 5.5 section |

Default to the latest Opus (Claude Opus 5.6) for the caller's tier unless they explicitly chose otherwise. The Sonnet target is Claude Sonnet 5.6 (`claude-sonnet-5-6`), the Haiku target is Claude Haiku 5.5 (`claude-haiku-5-5`), and the Fable target, for a caller who asks for Fable or the most capable model, is Claude Fable 5.2 (`claude-fable-5-2`). The Opus migrations layer: if you're on an older Opus, apply each version's section in order up to your target (e.g. 4.5 -> 4.8 means the 4.6, 4.7, and 4.8 sections in sequence). A 4.7 -> 4.8 move has no new breaking changes - see Migrating to Opus 4.8 below.

---

## Retired Model Replacements

Dates in this table and the next are for the Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) and Microsoft Foundry; Amazon Bedrock and Claude Models on Google Cloud (Google managed) set their own schedules. On the Claude API, requests to the models in this table return 404 - update immediately. Each replacement is the current model of its tier, as in Destination Models above; where the public deprecations page names an older model (such as Claude Opus 4.8 or Claude Haiku 4.5), use it only if the user asks for it.

| Retired model                 | Retired       | Replacement          |
| ----------------------------- | ------------- | -------------------- |
| `claude-sonnet-4-5-20250929`  | Nov 30, 2026  | `claude-sonnet-5-6` |
| `claude-opus-4-1-20250805`    | Aug 5, 2026   | `claude-opus-5-6`        |
| `claude-opus-4-20250514`      | Jun 15, 2026  | `claude-opus-5-6`        |
| `claude-sonnet-4-20250514`    | Jun 15, 2026  | `claude-sonnet-5-6` |
| `claude-3-haiku-20240307`     | Apr 20, 2026  | `claude-haiku-5-5`   |
| `claude-3-7-sonnet-20250219`  | Feb 19, 2026  | `claude-sonnet-5-6` |
| `claude-3-5-haiku-20241022`   | Feb 19, 2026  | `claude-haiku-5-5`   |
| `claude-3-opus-20240229`      | Jan 5, 2026   | `claude-opus-5-6`        |
| `claude-3-5-sonnet-20241022`  | Oct 28, 2025  | `claude-sonnet-5-6` |
| `claude-3-5-sonnet-20240620`  | Oct 28, 2025  | `claude-sonnet-5-6` |
| `claude-3-sonnet-20240229`    | Jul 21, 2025  | `claude-sonnet-5-6` |
| `claude-2.1`, `claude-2.0`    | Jul 21, 2025  | `claude-opus-5-6`        |

## Deprecated Models (retiring soon)

| Model                         | Retires       | Replacement          |
| ----------------------------- | ------------- | -------------------- |
| `claude-opus-4-5-20251101`    | Jan 22, 2027  | `claude-opus-5-6`        |
| `claude-mythos-preview`       | TBA           | `claude-mythos-5-2` or `claude-fable-5-2` (see Destination Models) |

---

## Model-ID Rename Quick Reference

| Old string (migration source)  | New string         |
| ------------------------------ | ------------------ |
| `claude-opus-5-5` | `claude-opus-5-6` |
| `claude-opus-5`             | `claude-opus-5-6`      |
| `claude-opus-4-8`              | `claude-opus-5-6`      |
| `claude-opus-4-7`              | `claude-opus-5-6`      |
| `claude-opus-4-6`              | `claude-opus-5-6`      |
| `claude-opus-4-5`              | `claude-opus-5-6`      |
| `claude-opus-4-1`              | `claude-opus-5-6`      |
| `claude-opus-4-0`              | `claude-opus-5-6`      |
| `claude-mythos-preview`        | `claude-mythos-5-2` (verified organizations) or `claude-fable-5-2` |
| `claude-fable-5-1`            | `claude-fable-5-2`     |
| `claude-mythos-5-1`           | `claude-mythos-5-2`    |
| `claude-fable-5`            | `claude-fable-5-2`     |
| `claude-mythos-5`           | `claude-mythos-5-2`    |
| `claude-sonnet-5-5` | `claude-sonnet-5-6` |
| `claude-sonnet-5`                | `claude-sonnet-5-6`     |
| `claude-sonnet-4-6`            | `claude-sonnet-5-6`     |
| `claude-sonnet-4-5`            | `claude-sonnet-5-6`     |
| `claude-sonnet-4-0`            | `claude-sonnet-5-6`     |
| `claude-haiku-4-5` (or `claude-haiku-4-5-20251001`) | `claude-haiku-5-5`      |

Sources older than the rows above (3.x, Haiku 3/3.5) follow the Destination Models table. Older aliases (`claude-opus-4-7`, `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-haiku-4-5`, etc.) are still active and can be pinned if you need time before upgrading - see `shared/models.md` for the full list.

### Amazon Bedrock model IDs

If the code uses the `AnthropicBedrockMantle` client (Python `anthropic[bedrock]`, TypeScript `@anthropic-ai/bedrock-sdk`, Java `BedrockMantleBackend`, Go `bedrock.NewMantleClient`, etc.) or targets `https://bedrock-mantle.{region}.api.aws/anthropic`, it is running on **Claude in Amazon Bedrock**. Every breaking change in this guide applies there unless its section names Amazon Bedrock as an exception, as the `computer_20251124` changes do. It serves the same Messages API shape, but model IDs carry an `anthropic.` provider prefix (exceptions below the table):

| First-party ID | Bedrock ID |
|---|---|
| `claude-opus-4-8` | `anthropic.claude-opus-4-8` |
| `claude-opus-5` | `anthropic.claude-opus-5` |
| `claude-opus-5-5` | `anthropic.claude-opus-5-5` |
| `claude-fable-5-1` | `anthropic.claude-fable-5-1` |
| `claude-fable-5` | `anthropic.claude-fable-5` |
| `claude-mythos-5-1` | `anthropic.claude-mythos-5-1` (limited availability, verification required) |
| `claude-mythos-5` | `anthropic.claude-mythos-5` (limited availability, verification required) |
| `claude-opus-4-7` | `anthropic.claude-opus-4-7` |
| `claude-sonnet-5` | `anthropic.claude-sonnet-5` |
| `claude-sonnet-5-5` | `anthropic.claude-sonnet-5-5` |
| `claude-haiku-5-5` | `anthropic.claude-haiku-5-5` |
| `claude-haiku-4-5` | `anthropic.claude-haiku-4-5` |

When migrating a Bedrock file, apply the same rename-table row as first-party, then keep/add the `anthropic.` prefix, unless the target is one of the models in the next paragraph. Do **not** generate a first-party `claude-*` ID for a Bedrock client - it will 400.

Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 and Claude Mythos 5.2 aren't on this endpoint (unless its docs page lists them): use the `bedrock-runtime` client in SKILL.md -> Amazon Bedrock with `global.anthropic.claude-fable-5-2` or `us.anthropic.claude-fable-5-2` (the same for the others). To move a Mantle file to one of them, change the client as well as the ID.

**API version on Bedrock:** Bedrock accepts API version `2026-10-21`, which the newest SDK majors send by default, only for Claude 4.7 and later models. If a Bedrock call stays on an older model, such as `anthropic.claude-haiku-4-5`, keep its SDK on the release it uses now instead of upgrading it (see the Platforms note in `shared/api-version-migration.md`).

**Skip for Bedrock:** the `code_execution_*` tool-version checklist item, the **Task Budgets** section (`model-migration-opus-4-7.md`), the advisor tool changes (in the later detail files), server-side `fallbacks` (use the SDK middleware), the Files API fixes, and the Models API call in Verify the Migration - none of these is available on Bedrock (see `shared/platform-availability.md` for the per-feature table). `effort`, adaptive/extended thinking, `output_config.format`, `thinking.display`, and token counting are available on Bedrock (token counting is unconfirmed for Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 and Claude Mythos 5.2); fine-grained tool streaming (`eager_input_streaming`) is listed for all models on Bedrock (`shared/platform-availability.md`).

> **`bedrock-runtime`:** the `InvokeModel` / `Converse` integration (with ARN-versioned IDs like `anthropic.claude-3-5-sonnet-20241022-v2:0`) uses a different request shape and model-ID format. This guide doesn't cover moving off those IDs; fetch the `bedrock-runtime` row in `shared/live-sources.md` if the user is migrating between the two Bedrock integrations. Newer models have no ARN-versioned IDs but are reachable through `InvokeModel` on `bedrock-runtime`, the only Bedrock route for Claude Opus 5.6, Claude Sonnet 5.6, Claude Fable 5.2 and Claude Mythos 5.2; `https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy.md` says what that route supports.

### Claude Platform on AWS

If the code uses `AnthropicAWS` / `AnthropicAws` / `anthropicaws.NewClient` / `AnthropicAwsClient` (or targets `https://aws-external-anthropic.{region}.api.aws`), it is running on **Claude Platform on AWS** - Anthropic-operated, same-day API parity. Model IDs are **bare first-party** strings; apply the rename table above **verbatim** and every breaking-change section in this migration guide (main file and detail files) unchanged. There is nothing to skip. Do **not** add an `anthropic.` prefix (that's Amazon Bedrock, a separate offering). See `shared/claude-platform-on-aws.md` for client/auth details.
