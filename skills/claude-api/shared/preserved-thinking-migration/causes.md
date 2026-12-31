# Preserved Thinking - Causes, Fixes, and the Keep List

> **Reference for `shared/preserved-thinking-migration.md`.** Not a workflow: the lookup the guide uses at Step 1.4, Step 2, and Step 3 - switching models, the cause index, the keep list, and failure modes. Step numbers refer to that guide. Exact lines, observations, recipes, long remedies: detail files at the end.

## Switching models mid-conversation

A `thinking` signature records the producing model, the conversation before it, and the previous thinking block. On replay: *model check* first (does the current model read this model's blocks?), then *prefix check* (conversation before the block unchanged?). `model` is not part of the record, so **a switch alone never fails the prefix check**, and switches work the same on every platform offering both models, Bedrock and Foundry included; a contrary platform list in this skill is out of date. Account rules still apply.

**A switch never fails the request** (observed 2026-09-03: upgrade, downgrade, round trip, downgrade-plus-edit, both `prefix_mismatch_behavior` modes). `"error"` makes *edits* loud, not switches; the model check has no error setting. An unreadable block is dropped for that call, reported with the beta header as `thinking_dropped` / `model_binding_mismatch`, not billed, with no diagnosis header; your `messages` array is never edited.

- **Upgrade** to a reader: nothing to do - kept, billed, `input_transformations: []`; an older block may carry no record for the new model, so an earlier edit does not invalidate it, only new turns can break. **Downgrade** to a non-reader: reasoning lost that request only. **Round trip:** nothing lost if history stays intact; back on the older model, exactly the newer blocks drop.
- **A reader prefix-checks what it reads** - moving up does not clear a pre-switch edit (observed 2026-10-14, Sonnet/Haiku 5.5 blocks to Opus 5.5). **A downgrade hides an edit for one request** (model check first; only `model_binding_mismatch`, even in `"error"` mode) - it surfaces on the next checking turn, so scan and measure every turn of a mixed-model conversation.
- **Non-Claude turns** appended as ordinary assistant `text`/`tool_use` (no `thinking`), nothing earlier changed, invalidate nothing; later Claude thinking stays valid.
- **Changing a tool description breaks the check:** tools compare as full definitions (name, description, `input_schema`); description/schema edit = `tool_schema_changed`, add/remove a plain tool = `tool_set_changed`. Reordering is fine; unreferenced `defer_loading: true` is outside the comparison. Freeze tool text, change by reference, or append a `tool_addition` under `inline-tools-2026-09-15`.

**Who reads whose blocks** (full lists, platforms, dates: `model-switching-details.md`; live list: Preserved thinking page, "Which model switches keep the reasoning on the Claude API"):

- Fable 5.1 reads Opus 5 and Fable 5 among earlier models; they cannot read Fable 5.1 blocks.
- Opus 5.5 (same prefix check, beside Fable 5.1, not under it) reads Opus 5, earlier Opus/Sonnet/Haiku, and on Claude API + Vertex AI Sonnet/Haiku 5.5, not Fable/Mythos. Fable/Mythos 5.1 (Claude API), Fable/Mythos 5.2, and Opus/Sonnet 5.6 read its blocks, no other model does - so Fable 5.1 -> Opus 5.5 is a downgrade.
- Sonnet 5.5 (same check) reads Sonnet 5, Opus 4.8, Haiku 4.5 and earlier, and on Claude API + Vertex AI Haiku 5.5, not Opus 5/5.5 or Fable/Mythos. Opus 5.5 (Claude API + Vertex AI), Fable/Mythos 5.2, Opus/Sonnet 5.6 read its blocks, no other model does. Its `thinking` type `"between_tools"` (for `"disabled"`) rejects `block_binding` (both = 400), so no `drop_block` there: append-only or strip from the edited turn; beta header alone lists `thinking_mismatch_allowed`.
- Haiku 5.5 (same check; Haiku 4.5 has none) reads Sonnet 5, Opus 4.8, Haiku 4.5 and earlier, not Opus 5/5.5, Sonnet 5.5, or Fable/Mythos. Opus/Sonnet 5.5 (Claude API + Vertex AI), Fable/Mythos 5.2, Opus/Sonnet 5.6 read its blocks, no other model does. `block_binding` only with `thinking: {"type": "adaptive"}`; with `"disabled"` (effort `high` or below) both = 400, no `drop_block`, history still checked.
- Fable/Mythos 5.2 are checked on **every account** - edited history is a 400 in `"error"` mode and unset, a drop in `"drop_block"`, no record-only mode (Fable 5.1: 400 possible, not certain). On the platforms in `shared/model-migration.md` -> Migrating to Claude Fable 5.2 -> Breaking change 2 they read each other and Opus/Sonnet/Haiku 5.5, Fable/Mythos 5.1, Opus 5, Fable/Mythos 5, earlier Opus/Sonnet/Haiku; **no earlier model reads theirs**, so every move away, refusal fallback included, is a downgrade.
- Opus/Sonnet 5.6 are checked on every account too (not yet observed directly). Both read Opus/Sonnet/Haiku 5.5, Opus 5, earlier Opus/Sonnet/Haiku; Opus 5.6 also Sonnet 5.6 and Fable/Mythos 5.2. No other model reads their blocks.

**Account binding.** Sonnet/Haiku 5.5, Fable/Mythos 5.2, Opus/Sonnet 5.6 blocks work only in the producing/linked account; another account succeeds with the block dropped pre-model (`organization_binding_mismatch` where applicable, silent without beta header; earlier models unaffected). Another account's block can also be left out if that account is not in good standing (Fable/Mythos, Opus 5/5.5/5.6, Sonnet 5.5/5.6, Haiku 5.5). Routing, not an edit: `prefix_mismatch_behavior` has no effect.

**Two finding shapes; only the second is a harness bug:**

1. **Routed to a non-reader.** `model_binding_mismatch` entries; probe `model_drops`/`model_drop_turns` apart from prefix breaks; `prefix_diff.py` prints `model_switch=A->B`, never a MISMATCH. Fix is routing: send the same `messages`, thinking included, to every model (exception 2c), keep beta header and `block_binding` where the `thinking` type allows it (`adaptive` on checking models), pin to the producing model if reasoning is needed or accept the loss, and report *reasoning lost by routing* beside prefix breaks.
2. **The switch triggers an edit.** (a) Stripping thinking on a switch or rebuilding history from what each model was shown (`predecessor_missing` from the middle; reasoning gone on return) - stop stripping; the API already omits what a model cannot read. (b) A re-rendered prompt/tool list persisting past the switch (fallback banner, prompt keyed to last responder), including a fixed prompt/tool set per model where one prefix-checks another's blocks: `system_rerendered`/`tool_set_changed`/`tool_schema_changed` on the first checking turn after (observed 2026-12-16: Sonnet 5.5 -> Opus 5.5 = 400 in `"error"` mode; Opus 5.5 -> Sonnet 5.5 -> back = 400 on return; `"drop_block"` drops only the other model's blocks; passes if other blocks carry no record, e.g. Opus 5; unreadable blocks are never prefix-checked). `prefix_diff.py` passes a round trip through a non-checking model (Claude API ID) when the return undoes a `system`/`tools` change, else flags the first switch and returns replaying new blocks even where the API accepts - confirm with the probe. Fix: same `system`/`tools` for any pair where one checks the other's blocks (others may keep their own, unchanged); per-model instructions and changes as appended `role: "system"` messages saying they replace the last model's; inside a tool loop, where Sonnet 5.5 can ignore those, labeled instructions in the shared `system`. (c) A shape the target rejects: a `thinking` configuration (validation 400 naming the field, not binding), or `role: "system"` with `tool_addition`/`tool_removal`/`clear_at` on a model the Mid-conversation system messages page does not list (e.g. Sonnet 5). Same `messages`, accepted `thinking`/shapes per model. Exception: omit `role: "system"` only for a rejecting model (still-in-force instructions/tools go in its top-level `system`/`tools`), keep them stored, resend full history on an accepting model; a diff flagging only that is not a finding.

## Cause -> detection -> fix

`pattern` is the header/diff word. Exact diff lines, `--scan` leads, tiers, full fixes: `cause-table-details.md`. Summary-plus-tail header word varies (`tail_kept`/`compaction_summary`/`unknown`): identify by `kind` plus diff lines.

| `pattern` (`kind`) | Cause | Fix in short |
|---|---|---|
| `system_rerendered` (`system_changed`) | System prompt rebuilt per request (time, cwd, account, memory/instruction files, flags, version) | Render once, store bytes with conversation, replay |
| `tool_set_changed` (`tools_changed`) | Tool added/removed after first request (late plugin/MCP, disconnect, permission) | Full set at start |
| `tool_schema_changed` (`tools_changed`) | Same names, description/schema text changed (date, token, live listing, version) | Freeze tool text, replay as sent |
| `system_and_tools_changed` (`multiple`) | Both re-rendered, messages untouched (connector on request 2, restart/resume) | Replay stored prompt/tools across restarts and model switches |
| `first_message_rewritten` (`blocks_modified`/`blocks_removed`) | Opening message carried rebuilt live context | Announce once, freeze |
| `rolling_truncation` (`blocks_removed`) | Oldest turns dropped whole, sliding window | Server-side compaction/context editing, simple compaction, or measured recorded strip / `drop_block` |
| `tail_kept` (`blocks_removed`) | Older turns removed/summarized invisibly, first + newest verbatim | As above; `drop_block` from compaction on or recorded strip, never mid tool-round; measure, decide, record |
| `compaction_summary` (`blocks_replaced`) | Older turns replaced in place by summary, tail intact | As above, or simple compaction (nothing older than summary), or on-demand compaction |
| `tool_results_rewritten` (`blocks_modified`) | Old `tool_result` trimmed/cleared after sending | Bound before first send |
| `tool_use_rewritten` (`blocks_modified`) | Old `tool_use.input` re-encoded/normalized | Echo exactly as received; normalize a copy for execution |
| `reserialized` (`blocks_modified`) | Lossy round trip through app message model | Persist/replay wire JSON; never rebuild from domain objects |
| `reminder_stripped` / `history_block_stripped` / `block_inserted` | Per-turn text injected then removed, or added after the fact | Turn-scoped system message (`clear_at: "next_user_message"`) after tool results, copies left in place |
| `system_block_rerendered` / `system_blocks_stripped` | Mid-conversation `role: "system"` re-rendered or dropped | Persist with transcript, replay verbatim |
| `media_stripped` (`blocks_removed`/`blocks_modified`) | Earlier images/documents dropped/downsized/placeholdered by cap | Downscale at ingestion |
| `image_url_resigned` / `media_content_changed` | URL-sourced media block or bytes changed | Bytes are compared, not URL - rotated URL to same bytes fine; cross-turn content via `file_id`/base64 from first request |
| `predecessor_missing` / `predecessor_reordered` (header `pattern=not_applicable`) | Thinking removed from middle or re-ordered | Contiguous window only (front/back, never middle) |
| `unknown` (`blocks_removed`/`blocks_replaced`) | Unnamed shortening or several edits | Read attribution lines; truncation/compaction fix |
| `foreign_prefix` (`unrelated`) | Block from another conversation (short: ordinary `multiple`) | Fix session keying |
| (no pattern) | Drop/400, nothing sent differs, digests match | Not a harness bug; report request id to Anthropic |
| `thinking_modified` (separate 400) | Replayed thinking text altered | Store/replay byte for byte |
| `model_binding_mismatch` (no pattern/header) | Routed to non-reader (downgrade, cheaper route, fallback) | Not an edit: same `messages` everywhere, keep field/header, pin or accept loss, report reasoning lost by routing |
| Switch-triggered `system_rerendered`/`tool_*_changed`/`predecessor_missing` | Persisting re-render or strip on switch; downgrade reports on next checking turn | Same `system`/`tools` where one checks another's blocks, per-model instructions per 2(b), never strip on switch; confirm diff flags with probe |

MCP connector: changing tool list edits Fable 5.2 blocks, not Fable 5.1/Opus 5.5; test or pin the list (`https://platform.claude.com/docs/en/agents-and-tools/mcp-connector.md`).

## Append-only forms under newer betas

Unavailable beta = table stands. Exact recipes: `append-only-betas.md`.

- **On-demand compaction** (`compact-2026-09-04`): background/keep-tail compaction, kept thinking valid, listed platforms/models only (not Fable/Mythos 5.2/Mythos 5.1 on Bedrock; `capabilities.compaction` reports on-demand compaction, not this form). Request carries exactly a sent request's `messages`/model/`system`/`tools`/`thinking`, beta header throughout; adopt signed block first, drop exactly summarized messages. Summarized instructions/tool changes/effort don't carry over unless block records `tool_changes`.
- **Tool changes by value** (`inline-tools-2026-09-15`; Claude API/AWS/Google Cloud Anthropic-managed/Foundry; by-reference also `bedrock-mantle`/Vertex AI): `tools` as first sent; appended `role: "system"` `tool_addition` with full definition (new/same-name change), `tool_removal` by reference. Header covers by-reference too.

## Keep list - what never to flag

Out of the report, or a "checked, fine" line:

- Reordering tools; unreferenced `defer_loading: true` tool; adding/moving/removing `cache_control`.
- Changing `model`, `max_tokens`, sampling parameters, `tool_choice`, `metadata`, `stop_sequences`, `stream`, `service_tier`, `output_config` (incl. effort), or `thinking` configuration - none is in the compared prefix (model change = separate model check). Headers neither, except a beta injecting a server-side tool (code execution, web-search fallback) changes the tool set under an identical body.
- String vs single text block of same text; leading/trailing or whitespace-only text; JSON key order; `1` vs `1.0`; rotated URL, same bytes.
- Removing thinking from start, end, or all (docs' "Leave out thinking"): kept blocks an unbroken run, cost is reasoning not validity; blocks with nothing between them in a turn are checked together - all or none (`prefix_diff.py` doesn't test this); keep thinking on a turn whose `tool_use` awaits its `tool_result`. Never: middle removal (invalidates all after) or reinserting a removed block (invalidates blocks produced while gone).
- In a `fallback` turn, omitting `thinking`/`redacted_thinking`/client `tool_use`/unpaired `server_tool_use` before the final `fallback` block from first send-back (full list: Refusals and fallback page); `fallback` stays put.
- Server-side API adds/rewrites (threshold compaction, context editing, thinking clearing, injected text); `role: "system"` and cleared turn-scoped messages left in place verbatim.

## Failure modes to avoid

Full remedies: `failure-modes-details.md`. Check before the report:

- **Slice never replays thinking** (first request, short turns, stripping harness) - replayed count before drop count. **Entries, not breaks** - stale blocks re-fail; report first break per conversation and its turn.
- **Header over body** - header is best-effort/unpublished, `input_transformations` is the contract. **Header-only as enforcement test** - records `thinking_mismatch_allowed`, drops nothing; set `prefix_mismatch_behavior` to measure cost. **Misspelled field** - only `block_binding.prefix_mismatch_behavior`; probe removes other keys and says which.
- **Capture from app objects** (hides re-serialization; capture at HTTP layer); **replaying another organization's conversation** (drops undiagnosed; use producing org's key); **bundling fixes** (one cause per diff, re-measured).
- **Compaction rewrite as required** - without `compact-2026-09-04` no append-only client form; measure, choose `error`/`drop_block`, record. **`drop_block` as done** - succeeds without fixing the edit, can raise output tokens every turn, invalidates cache from first dropped block, affects quality/latency; measure with it, recorded stopgap/planned-drop only, count `prefix_binding_mismatch` per session, evals before relying (Step 2.4), fix the edit.
- **Resending refused body / per-request session fix** - retry once with beta + `"drop_block"`, store choice with session across restarts; where unsendable, thinking off, or secret/personal/injected text removed, strip named + all later thinking and leave out (all thinking if `role: "system"` or same-role neighbours in history). Session failing every request has the edit stored; find it for new sessions.
- **Rewriting library/proxy/gateway** - forward `anthropic-beta`/`block_binding` unchanged, return `input_transformations`, never move `role: "system"` into top-level `system`, disable tools via `tool_choice: {"type": "none"}`, log catch-strip-retry, don't hide the 400.
- **Beta name never arrives** - sending differs by platform (Bedrock InvokeModel: body `anthropic_beta` array; several betas comma-separated in one header, Google Cloud reads one). No `thinking-binding-controls-2026-08-01` = no `input_transformations`, silent drops, no clean-history evidence.
- **User's words as system message after a tool result (Sonnet/Haiku 5.5)** - may be ignored as untrusted; `text` block after last `tool_result` in same `user` message, harness notices in separate system message after, never same block; no reminder after every tool result on Sonnet 5.5.
- **Editable text as instruction** - file others can change / untrusted stored memory only in `tool_result`, first version included; expected-follow file in user message, sole-control in system. **Moving a file out of a running conversation** invalidates earlier thinking (observed 2026-12-16): `tool_result` form from the start in new conversations; running: keep old text + append `tool_use`/`tool_result` version pairs, or move + delete all earlier thinking once between tool rounds, recorded.
- **Keeping a secret to keep thinking** - remove secret/personal/injected text everywhere, delete thinking after first appearance (all if in `system`/`tools`); `drop_block` leaves blocks stored, not enough. Undo tool calls since an injected result.
- **Shipping fix into running conversations** - each keeps last successful `system`/`tools`/opening message; new text to new conversations; safety removals as appended `tool_removal`/system messages; secrets removed with all thinking deleted; per-model pairs keep last version + `drop_block` (`adaptive`), else shared pair + delete earlier thinking once.
- **Unrecorded strip** fails every turn. **Unset production value** - defaults differ, record-only now can 400 later; set and monitor. **No error today != none tomorrow** - except Opus/Sonnet 5.6, Fable/Mythos 5.2, Mythos 5.1, unset may or may not 400 (Bedrock/Vertex: accounts/projects first using Claude there on/after August 31, 2026); moving org/cloud resets nothing. **Model check != prefix check** - `model_binding_mismatch` is expected/unbilled; only `prefix_binding_mismatch` is a finding.

## Detail Files

- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/cause-table-details.md` - tier, cause, exact diff line, `--scan` lead, full fix per pattern. Open with `muse.read` when attributing a finding.
- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/model-switching-details.md` - observed switch behaviour/dates, full who-reads-whose/platform/account rules. Open with `muse.read` when routing between models.
- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/append-only-betas.md` - exact compaction/inline-tools recipes, availability, forbidden fields, adoption, MCP forms. Open with `muse.read` before implementing either beta.
- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/failure-modes-details.md` - failure modes in full (measurement, `drop_block`, 400s, proxies, beta delivery, placement, secrets, running conversations). Open with `muse.read` before the final report.
