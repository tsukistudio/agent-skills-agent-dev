# Preserved Thinking - Keeping Earlier Reasoning Valid Across a Conversation

> **Arrived via `/claude-api preserved-thinking-migration` or opened this directly?** Execute the steps in order; do not summarize the guide back. Presenting the break profile, ranked causes, and measured result of each fix IS the execution. Step 0 to Step 4's two deliverables: the break profile and the changes.

Measure in **conversations that keep their reasoning, not requests that pass**: one edit invalidates later blocks and re-fails on every replay. Did this conversation break, and at which turn, shows whether a fix worked.

**The check.** On preserved-thinking models (Claude Fable/Mythos 5.2 and 5.1, Opus 5.5+, Sonnet 5.5+, Claude Haiku 5.5 today; 5.6 models also enforced - the Prefix checks page lists models and says go append-only), each `thinking` block's `signature` records its producing conversation - top-level `system`, the `tools` set, every message before the block - and model. On replay the API recomputes that record and requires a match; a separate model check decides whether the current model can read the block (`causes.md`, "Switching models mid-conversation"). Changing nothing already sent, even indirectly, never notices. Rewriting earlier turns - truncation, client compaction, re-rendered system prompt, tool list growing when a plugin connects, reminder injected then stripped, old tool results trimmed, media cap, lossy round trip through app message types - loses reasoning after the edit (`drop_block`) or fails the request (`error`). The check compares the conversation *as sent*, so server threshold compaction/context editing never count as edits. If the check is new, read first: `shared/model-migration.md` -> Migrating to Claude Fable 5.1 from Claude Fable 5 -> **Breaking change 3**. This workflow finds which edits *this* harness makes, proves them with the API's response, fixes one at a time, and proves each fix the same way.

In `shared/preserved-thinking-migration/` (paths relative to skill base; prefix it, run from user's project): `prefix_diff.py` diffs consecutive bodies in API vocabulary (`--scan` greps for culprits); `drop_block_probe.py` replays captures and records drops per turn/conversation (`--self-test`, Step 0.5); `causes.md` holds model-switch rules, cause table, keep list, failure modes (read by Step 1.4). Both scripts dependency-free Python 3, credentials only for probe live modes, never printed. Detail files there hold long text - open the one each step names; don't work from summaries where a step says read.

## Severity tiers

Tier every cause first. **Tiers 0-2 are one-time fixes; 3-4 recur** on every conversation reaching them, so measure before deciding. Rank tier first, then reasoning lost within tier.

| Tier | Causes | Action |
|---|---|---|
| 0 Fine | `cache_control`; tool reordering; server threshold compaction/context editing; retry; regenerate/rewind/checkpoint/branch; latest turn edited+resubmitted; model switch | Nothing; keep out of report |
| 1 Accidental | System prompt re-rendered per request (date, counter, live state); SDK/domain round-trip drift | Remove the edit |
| 2 Fixable | Tool set changed mid-conversation; same-name tool description/schema rebuilt; reminder injected then stripped; tail state re-rendered | Append-only form (Step 3): `tool_addition`/`tool_removal`, entry left in `tools`; same-name change only under `inline-tools-2026-09-15`, else first-sent bytes or new name; append tail state |
| 3 Recurring | Tail-kept or background compaction; rolling truncation; pinned document rewritten every turn | Measure, decide. Without `compact-2026-09-04` no append-only client form: `drop_block` from swap onward or strip kept thinking; simple synchronous compaction recommended. With beta, append-only |
| 4 Stop | Prefix surgery to save cost; missing predecessor; unrecorded strip-and-retry | Stop - but still remove secrets/personal/injected text (`causes.md`) |

## Step 0: Scope, quality bar, baseline

**Does the harness change earlier turns, system prompt, or tool list, even indirectly (URL bytes, unpinned MCP list, proxy)? If not, stop** and say so.

Enforced mismatch defaults to **400**. `drop_block` is opt-in, not a fix: dropped blocks are unbilled, but Claude re-creates unread reasoning, possibly raising output tokens - a stopgap.

Establish three things from request/repo, asking the user where they don't answer (capture, test slice, live replays, and which edits are deliberate need them). State all three atop the report; baseline may read "pending Step 2".

1. **Scope.** Nothing to migrate if Claude Code/claude.ai/Managed Agents manages history, or Agent SDK does with stable system prompt. Otherwise named files, or every `system`/`tools`/`messages` builder and path touching them between requests (compaction, injection, media, persistence/resume, restart/deploy, plugin/MCP, sub-agents, model switching); separate traffic classes separately. Establish **platform** (beta names shared, delivery differs; `shared/platform-availability.md`), **model**, **whether production 400s today**: Fable/Mythos 5.2 + 5.6 enforce for all accounts; Fable 5.1, Opus/Sonnet/Haiku 5.5 unset may or may not (Bedrock/Vertex: first use there on/after August 31, 2026); Mythos 5.1 by default; field opts in; Batches 200 either way. Confirm from production responses. Read `scope-enforcement-and-capture.md` for full scope/conversions.
2. **Quality bar.** Find eval/tests. Most fixes preserve behavior; replacing compaction, boundary drops, changing what's told/trusted need the eval (safety never waits). No eval: say so, don't stop; Step 3 minimal recipe.
3. **Baseline.** Before any fix, from Step 2 on one slice: share of conversations with >=1 break, and each first-break turn. Note existing eval score (clean only if those runs had no 400s from this check).

## Step 0.5: Prove the mechanism is wired

Before trusting measurements, run the self-test: mint a block, replay honestly (expect `input_transformations: []`), replay with first user message edited (expect `thinking_dropped`, `prefix_binding_mismatch`; Claude API diagnosis header `pattern=first_message_rewritten`):

```text
python3 shared/preserved-thinking-migration/drop_block_probe.py --self-test --model <target model id> --yes
python3 shared/preserved-thinking-migration/drop_block_probe.py --self-test --model <target model id> --yes --mode error   # expect 400
```

Three billed requests: state cost, get approval first. Probe always sends beta `thinking-binding-controls-2026-08-01` (add `--beta` for others) and is first-party only; Bedrock/Vertex: account's client, read `input_transformations`. No drop on edited replay (`NOT WIRED`, exit 1): stop - wrong model/platform/header/spelling, or gateway dropping header/field; run through production's path. Honest replay dropping: stop, something already edits history - finding one. Record both. Auth: `scope-enforcement-and-capture.md`.

## Step 1: Find the edits

Evidence, in order: API diagnosis, body diff, code.

### 1.1 Capture what the harness sends

Exact bodies, few normal conversations: every request in order, wire JSON, `thinking`/`signature` verbatim; include compaction-triggering, plugin-connecting, resumed/restarted where they exist. HTTP layer, not app objects; after any gateway/proxy/router. One `.jsonl` per conversation; 10-30 = Step 2 slice. Body + `anthropic-beta` only, never keys; MCP token as sent, so test-scoped, rotate after. Captures can't be redacted without breaking measurement: outside repo/ignored, never commit (nor derived evals), delete after. No capture yet? Adding it is first diff. Details: `scope-enforcement-and-capture.md`.

### 1.2 Diff consecutive pairs

```text
python3 shared/preserved-thinking-migration/prefix_diff.py captures/conversation-0001.jsonl
```

Pairs report `MATCH`/`MISMATCH` in API vocabulary with attribution lines (site, first changed character). Heed `replayed thinking blocks...: N` (N=0 proves nothing) and `CHAIN-BREAK` - a break: kept blocks must be a contiguous window, so middle removal/reorder fails the next block. Comparison ignores what API ignores (scope detail lists); interior whitespace, `tool_use.input`, tool-result text, image bytes count. Script `pattern` is a guess; API header is authority.

### 1.3 Read the code

```text
python3 shared/preserved-thinking-migration/prefix_diff.py --scan path/to/repo
```

Scan output is **regex leads, not findings** - confirm via pair diff/API; no leads is not compliance. Scan optional, checklist mandatory: read the full checklist in `scope-enforcement-and-capture.md` and check prompt assembly (per-request content in `system`/first message), tool declaration (live-state `tools`, dynamic descriptions), history management (windows, summaries, micro-compaction, media caps, verbatim tail after summary), one-request injection, mode swaps, tools named in prompt behind a dispatcher, persistence/resume/restart re-rendering, thinking filtering/reordering/truncation/unrecorded strip-retry, and cross-conversation session keying.

### 1.4 Name each edit; deliberate or accidental?

Record `pattern`, code site, traffic class, and deliberate (relied-on compaction, user reset) vs accidental (needless timestamp, plugin landing on request 2). Accidental: remove in Step 3. Deliberate: append-only form, or measured-and-decided where none exists. Read `causes.md` now; check candidates against its keep list before reporting.

## Step 2: Measure with `drop_block`

API response is ground truth. Before running/interpreting, read `measurement-details.md`.

### 2.1 Request shape

Beta header plus explicit behavior on every slice request - that enforces and adds the report:

```http
POST /v1/messages
anthropic-beta: thinking-binding-controls-2026-08-01

{"model": "<target>", "max_tokens": 4096,
 "thinking": {"type": "adaptive", "block_binding": {"prefix_mismatch_behavior": "drop_block"}},
 "system": ..., "tools": [...], "messages": [ ...full history, thinking verbatim... ]}
```

Field without header: 400 (`block_binding: Extra inputs are not permitted`), check did not run. Header without field: no enforcement, no change to model input; failures listed as `thinking_mismatch_allowed` - zero-risk production discovery. Values exactly `"error"`/`"drop_block"`. Keep the rest as production sends; probe changes only outside-prefix fields and prints each. Thinking-type interactions in detail file.

### 2.2 Response surfaces

Detect from request diff; surfaces confirm/explain, in reliability order:

1. **`input_transformations`** - the contract. With header, present on every thinking-model response: `[]` or per-block `thinking_dropped` (removed) / `thinking_mismatch_allowed` (failed, no error, reached model, billed). `path` indexes sent `messages`. Reasons: `prefix_binding_mismatch` (history changed - this workflow), `model_binding_mismatch` (non-reader model - not a code bug), `organization_binding_mismatch` (another account's block). Dropped unbilled; ignore unknown values; no header = field absent, drops silent.
2. **Diagnosis header** `anthropic-thinking-prefix-mismatch` if present - unpublished, may vanish, can be missed streaming. `pattern`/`changed_validated` are hints; absence is "no diagnosis", not "no break".
3. **`error`-mode 400 text** - same diagnosis as a sentence, usually naming first changed path; rejected pre-output, same-body retry fails identically.

`/v1/messages/count_tokens` runs the same check free, without sampling: cheapest first-break pass, but no `input_transformations` (where, not how many). No surface names the code line; Step 1 does.

### 2.3 Run the slice

```text
python3 shared/preserved-thinking-migration/drop_block_probe.py captures/ --dry-run
python3 shared/preserved-thinking-migration/drop_block_probe.py captures/ --yes --count-tokens --mode error  # free first pass
python3 shared/preserved-thinking-migration/drop_block_probe.py captures/ --yes --json probe.json         # drop_block replay
python3 shared/preserved-thinking-migration/drop_block_probe.py captures/ --yes --mode error              # loud arm
```

Nothing sent without `--yes`. Exits: probe 0/1 inconclusive/2 broke; diff 1 on mismatch/chain break. Replay costs money (server tools may rerun; probe caps `max_tokens` 16, sets `tool_choice: "none"` - never strip capture tools instead): estimate at current fetched rates, approval once for whole budget. Same-organization key or drops undiagnosed.

**Count new dropped blocks per conversation, not entries** - stale blocks re-fail every replay. Key blocks by `signature` (`redacted_thinking` by `data`) via entry `path`, never path alone (paths shift). Probe summary: `first_break_turn`, `distinct_dropped_blocks`, patterns; break share is the baseline.

**Suspect the slice first.** No replayed thinking = perfect score proving nothing; check count every run (first requests replay none; adaptive models may skip thinking; stripping harnesses; captures must be target-model). Little production thinking is an exposure finding, not a pass.

### 2.4 Three arms (eval exists)

Arm 1: current harness, existing score, no run. Arm 2: `drop_block` in eval config only; join transformations to score/tokens. Arm 3: post-fix; target zero `prefix_binding_mismatch`, score within noise of Arm 1. Report per traffic class.

### 2.5 Caveats

- Keep-tail/background compaction: no append-only client form without `compact-2026-09-04`. Server compaction/context editing, simple compaction, recorded strip, or `drop_block` (same loss, less explicit). Measure kept scheme (Arm 2), record decision.
- Same-name tool changes/re-listing connectors: by-reference `tool_addition` cannot express them; rename-and-withdraw rarely worth it. Without `inline-tools-2026-09-15`, freeze tool text per conversation.
- Cloud platforms run the check too; verify beta availability per platform. No controls: recorded, persisted strip-and-retry.
- Batches: unset field never fails an item, no diagnosis header; set `"error"` to fail items.
- Unset field may be record-only (header-alone entries are a lower bound, safe production pass). Copying the field into production before fixes opts every breaking conversation into loss/failure at once. Do not.
- Only `prefix_binding_mismatch` is the metric; `model_binding_mismatch` is expected/unbilled but still lost reasoning - report apart.

## Step 3: Fix one cause per diff, re-measure, keep or revert

Order by **reasoning lost** within tier: sum `distinct_dropped_blocks` by first-break pattern.

Several causes on one request: unit is the **attribution line**, not pattern (API reports only earliest edit, `kind=multiple`). Every pair-diff line = one edit/site, own diff, measured by that line disappearing. Probe only when whole first-break pair is clean - drop count can't move while any edit there remains, so flat probe after one correct fix is no reason to revert. Diffs **proposed by default** (line + proving measurement), **applied only when user asks**; then pair diff, probe same slice, Arm 3 if eval + behavior change. No-change = miss (extend slice) or wrong diagnosis; clears line but moves eval = record, revert unless safety. Judge by slice, never one conversation.

Remove accidental edits. Deliberate edits take append-only forms: **transcript is source of truth; add at tail, never write into head.** Read full recipes in `fix-recipes.md` before implementing; pattern map in `causes.md`. In short:

- **Freeze prompt:** render `system` once, store/replay bytes across restarts/deploys. Per-request facts to first user turn or appended `role: "system"`, then deltas. Untrusted text only in `tool_result`. Fixing `system`/`tools`/opening is an edit - running conversations keep last successful versions.
- **Tools once, never edit entries:** >=1 non-deferred tool first request if tools may be used. Small set upfront (`defer_loading: true` if unready), stored/replayed. Late/catalogue/search: append deferred + `tool_addition` in appended `role: "system"` (beta `mid-conversation-tool-changes-2026-07-01`, after user message); never regular append. Withdraw via `tool_removal`, definition stays. Freeze description/schema.
- **Reminders stay:** turn-scoped `role: "system"` with `clear_at: "next_user_message"` after its `tool_result` (beta `mid-conversation-system-clear-at-2026-08-21`), earlier copies byte-identical; without beta, `text` block after `tool_result`s, copies left. Persist all mid-conversation system messages, sub-agents included.
- **Size before sending:** truncate/downscale/count at ingestion; later trimming via server context editing/compaction only. Images: downscale first; else inside `tool_result`s for server clearing; client caps remain recurring edits; `file_id` fixes byte drift, not tokens.
- **Echo wire bytes:** persist `messages` as sent, assistant content as received, `tool_use.input` exact; never rebuild from domain objects.
- **Compaction:** prefer server compaction/context editing (`messages` check restarts after threshold block; `system`/`tools` still checked). Client-side simple compaction: summary + new turn, nothing older. Never mid tool-round. Verbatim tail: deterministic recorded thinking strip. `compact-2026-09-04`/`inline-tools-2026-09-15` make keep-tail/background and by-value tool changes append-only where available - measure as another scheme.
- **Thinking removal:** contiguous run only (front/back/both), never middle, never reinsert. Forced strip-retry: from rejected block onward, persisted.
- **Conversations apart:** `foreign_prefix` = session-keying bug; move reasoning only via unchanged fork or summary.
- **No append-only form:** diff is the decision - measure Arm 2, choose `"error"`/`"drop_block"` explicitly under header, log, record *measured and decided* with cost.
- **No eval:** 20-30 frozen real conversations, cheapest fitting judgment, pass rate beside break share, three arms one budget.

**Production setting is its own last diff:** explicit `"error"`/stopgap `"drop_block"` under header, never unset. Explicit user approval, zero new drops for fixed causes, never production `"error"` with an unfixed cause - `"error"` in CI (one multi-turn capture per class). Alert on first `prefix_binding_mismatch` per conversation. Check `causes.md` failure modes before reporting.

## Step 4: Deliverables

1. **Break profile and plan:** Step 0 assumptions, Step 2 baseline (break share, first-break distribution, replayed-thinking coverage), causes ranked by reasoning lost (pattern, site, deliberate?, cost); no-form causes *measured and decided* with setting.
2. **Changes:** one diff per cause in order, tagged *applied and measured* (before/after share + first-break; Arm 3 if eval), *proposed*, or *needs an eval*; plus production setting as last approved diff, CI replay, alert. "No changes recommended" (thinking replayed most turns, nothing dropped) is success - say it plainly.

Report order, required columns, source URLs (snapshots; pages win): read `report-and-sources.md`.

## Detail Files

- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/scope-enforcement-and-capture.md` - Steps 0/0.5/1 in full. Open with `muse.read` at those steps.
- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/measurement-details.md` - Step 2 in full. Open with `muse.read` before running/interpreting replay.
- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/fix-recipes.md` - Step 3 recipes in full. Open with `muse.read` before implementing a fix.
- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/report-and-sources.md` - Step 4, report skeleton, sources. Open with `muse.read` when reporting.
- `~/workspace/custom-skills/claude-api/shared/preserved-thinking-migration/causes.md` - model switches, cause table, keep list, failure modes, own detail pointers. Open with `muse.read` at Step 1.4 and for pattern/routing/failure questions.
