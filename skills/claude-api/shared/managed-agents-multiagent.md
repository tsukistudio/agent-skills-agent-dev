# Managed Agents - Multiagent Sessions

A coordinator delegates to other agents in one session. All **share container/filesystem**; each runs in its own persistent, context-isolated **thread** (own history, model, system, tools, MCP servers, skills); follow-ups retain prior turns.

SDK sets `managed-agents-2026-04-01` on `client.beta.{agents,sessions}.*`; no extra header needed. Guide/bindings: `https://platform.claude.com/docs/en/managed-agents/multiagent-orchestration.md`.

---

## When to use it - start with `self`, then add cheaper workers

**If the work splits into independent pieces** — several sources to research, many files or records, "look into N things, then summarize" — or one piece would fill the context with reading, **use a multiagent session instead of one long single-threaded loop.** Each piece runs in its own thread with a fresh context, threads run in parallel in the same container, and only each subagent's report returns, so the coordinator's context stays small. No orchestration code: the coordinator gets delegation tools automatically and decides when to use them; your client still creates one session and reads one stream. Give every such agent dynamic workflows too, with a `system` line saying when to start a workflow run (§ Dynamic workflows) — a run handles many pieces, such as hundreds of documents, better than a roster.

**Not for one question at a time.** An agent that answers one at a time (Q&A over documents, a tutoring solver, a support agent) works out each answer itself: no roster of solvers, checkers, voters or auditors redoing the same answer, and no client-side second pass — re-check loop, another session or model call — however strongly accuracy is stressed; each extra pass multiplies the cost of every answer. A non-model check in your own code (e.g. each cited quote appears word for word in the source) is fine, as is sending a failing answer back to the same session a few times at most. For accuracy, give it the documents and tools it needs, tell it in `system` to check its own work before replying, and raise effort above the model default (`model: {"id": ..., "effort": ...}` — `shared/managed-agents-core.md` § Effort on the agent model); on Claude Fable 5.2 / Mythos 5.2 go above `high` only where a gain is measured. An advisor (§ Advisor) is a separate choice, not an extra pass. If the user explicitly asks for a checker, build it and say what it adds to every answer's cost. Exception: one question needing many sources/files read may delegate that reading to copies of itself (Step 1, but `workflows: {"type": "disabled"}` and no run sentence in `system`); only hundreds of documents keeps workflows on. A team of helpers/specialists the user asks for is a team, workflows on, even one item at a time.

**Step 1 — roster is the agent itself:** only entry `{"type": "self"}`; coordinator delegates self-contained sub-tasks to copies of itself (same model/system/tools, minus delegating further) and combines reports. Workflows on, with the `system` run line. Session: `async_tools={"type": "enabled"}` plus a budget cap including runs, e.g. `max_list_cost` amount `"2500"` USD = $25.00.

**Step 2 — cheaper reading worker:** add an agent on Haiku 5.5 (Sonnet 5.6 for more judgment), narrow `system`, only needed tools, next to `self`. Roster entries are references: the worker uses its own model/system/tools and billing; the large model plans, checks, synthesizes.

**Step 3 — specialists** with own model/`system`/tools, rostered by ID next to `self`; one agent can spawn many times (e.g. parallel reviewers), lead de-duplicates and checks. Same for pipelines (extractor → verifier → lead writing `/mnt/session/outputs/`). Put paths in every task: filesystem shared, conversation not.

- **Good fits:** parallel research; bulk reading without filling the coordinator's context; narrow specialists. **Poor fit:** small single-step tasks — every delegation costs a round-trip and re-briefing.
- **Write `name`/`description` for the coordinator**, which chooses whom to spawn from them (`self` is listed under the coordinator's own name): say what each agent is good at and what to hand it. Names unique across the roster; never name an agent `self`.
- **Say how to delegate in the coordinator's `system`** — what to hand off to whom, how many at once, what to keep, what is too small (sample: *Delegating to subagents* in `shared/model-migration.md`). Subagents see none of the coordinator's conversation: each task carries its paths, constraints, report format. Spawning returns immediately; the report arrives in a later coordinator turn.
- **Web domain lists layer, never widen:** a roster agent is bound by its own `allowed_domains`/`blocked_domains`, every caller's, and the coordinator's current lists (allow intersect, block union). Disjoint allow-lists leave the tool present but every call fails `url_not_allowed`; keep roster allow-lists inside the coordinator's (`shared/managed-agents-tools.md`).
- **Limits:** 20 roster entries (at most one `self`, each spawnable many times), one level of delegation (a roster member must not have its own `multiagent`), 25 child threads per session idle included — archive finished threads for more (advisor and workflow-run threads exempt).

---

## Declare the roster on the coordinator

`multiagent` is a **top-level field** on `agents.create()`/`agents.update()` — not a `tools[]` entry, not on `sessions.create()`. Type `multiagent_20261001`; `subagents.predefined_agents` lists up to 20 entries. Workflows are on unless `{"type": "disabled"}`: write `{"type": "enabled"}` plus the `system` run line, unless the user said no workflows or keep cost down. The roster resolves from the coordinator's config, so `sessions.create()` needs nothing for it; with workflows on, give the session a budget (`shared/managed-agents-core.md` § Session budgets).

| Entry | Shape | Notes |
|---|---|---|
| String | `"agent_abc123"` | Latest version of a stored agent |
| Reference | `{type: "agent", id, version?}` | Omit `version` to pin latest at coordinator save time |
| Self | `{type: "self"}` | Coordinator spawns copies of itself |

An advisor is the `advisor` member, never a roster entry (§ Advisor). `subagents.inline_agents` (default on) lets the agent delegate to agents it defines itself, running on the coordinator's model with all its tools; when the roster pins cheaper workers/narrow tools, set it `{"type": "disabled"}`, and do the same under `workflows` listing those workers in `workflows.predefined_agents`.

Session `agent_with_overrides` apply to the **coordinator and its `self` copies** only; ID-referenced roster agents always use their as-created config. The coordinator gets `list_agents` and `send_to_agent`. **One level only, enforced:** rostering an agent that itself has `multiagent` (either type) is a validation error. **Inference geo pins must be roster-uniform** (`model.inference_geo`): coordinator and every member same value or all unset, else 400 at save and at session-create `model` override.

**Moving off the `coordinator` type.** The older `{"type": "coordinator", "agents": [...]}` delegates only to listed agents and can't start runs. Move in one `agents.update()` sending the whole block: `multiagent_20261001` with `agents` entries as `subagents.predefined_agents`, an advisor entry as `advisor: {"type": "enabled", "model": ...}`, `workflows: {"type": "enabled"}` (unless user said no/cost down; include the `system` run line in the same update and tell the user), `subagents.inline_agents: {"type": "disabled"}` and the same under `workflows` with those agents in `workflows.predefined_agents`; if the advisor was the only entry, `subagents` and `workflows` both `{"type": "disabled"}`. A type change replaces the whole block — omitted members take defaults; existing sessions keep the old block. On Amazon Bedrock only the `coordinator` type is accepted and advisor models are unavailable; elsewhere `multiagent_20261001` needs the beta header above. If the API rejects the type, show the user the error; don't change beta headers the code sends.

---

## Dynamic workflows - on for every team of agents

On for every agent using other agents / job with many pieces: the agent writes a **workflow** (many agents in phases), the server runs it in the background as a **workflow run**. `multiagent: {"type": "multiagent_20261001", "workflows": {"type": "enabled"}}` — not Claude Code's `Workflow` tool.

**User said no / keep cost down** ("keep it cheap") at any point: write `workflows: {"type": "disabled"}` (default on) and say in the closing reply they are off and how to turn them on. Silence is not a no. **When turning them on**, say in the closing reply: on, what they do for this job (agents through its pieces in phases in the background, no batching past roster capacity), every run agent uses tokens so a session budget is needed, how to turn off, and that the agent is built on Claude Managed Agents (one sentence on why, if the project/CLAUDE.md/memory already uses it).

**Roster vs workflows vs neither.** Workflows work with/without roster/advisor; a run uses `workflows.predefined_agents` plus agents it defines, not the roster. Roster: scoped tasks to cheaper/specialist agents in listable threads. Workflows: many pieces/parallel/long work; more pieces than 25 child threads always means a run. Neither: simple agents, one-question agents without fan-out (self-copy reading: roster, workflows disabled; user-asked team: workflows on).

**Defaults/shape.** Omitted: `workflows`/`subagents` enabled, `advisor` disabled — write `workflows` out anyway. Each `predefined_agents` ≤20 roster-form entries; `inline_agents` defaults enabled under both, disabled with an empty list is 400. Same block in `ant apply` YAML. Use SDK types (`BetaManagedAgentsMultiagent20261001Params`, `workflow_run.*`); older SDK: ask to upgrade (Python ≥1.13.0), else cURL/`ant` + note — never cast/silence the checker.

**Always add a conditional `system` run line** ("When asked to review more than a few contracts, start a workflow run that reads them in parallel and combines the findings. Review one or two yourself, without a run."). No API starts a run — `user.message` describes work, agent decides (users can ask for a run). Never "always use a workflow run": run agents use tokens. Prompt may shape runs: second review of every item if a miss is costly (+~1 agent/item, say so; batch near 1,000-thread limit; omit if cheap/fast), failure isolation, give agents date/time, time limit under 24h default lifetime.

**Run agents:** listed keep own config; defined get system from workflow, session model, session `tools`/`mcp_servers`/skills (all today, not promised), policies kept.

**Update/off/budget.** Same-type update merges level by level (each object needs `type`; omitted keeps stored; `null` restores defaults incl. nested; `predefined_agents` replaces; member changing `type` replaced whole). Omitting `multiagent` keeps it; type change replaces block. Off = `{"type": "disabled"}`, never `null`. Existing sessions keep creation setting. `multiagent` agents can't be rostered/predefined. `ant__...` tools must be renamed/removed in updates; new sessions involving such an agent 400. Budget set at session creation only; runs pause/resume at it; amounts are cents (`"25000"`=$250).

**Following a run.** Events on the primary stream (session listing too; no webhooks); workflow itself and run-management calls aren't shown. Track `workflow_run.created` (`wrun_` id, name, description, `phases`) to `status_ended`; switch on `result.type` first (`completed`/`stopped`/`error`, unknown = ended otherwise). `workflow_run.error` isn't an end: error-ending runs send it before `status_ended`; refused starts (10 open runs: `max_workflow_runs_error`) send it with `workflow_run_id: null`. Phase events show openness, not success. After `status_ended` the agent takes a turn on an off-stream ending notice — don't wait for `agent.thread_message_received`. Done = first idle `end_turn` with no run open (`requires_action`/`budget_reached`/`retries_exhausted` don't settle it; notice turn may start another run). No list-runs endpoint: reconnect by listing `created`/`status_ended` events. Run threads carry `workflow_run_id`, are exempt from the 25 limit, server-archived by run end.

**Reading the workflow the agent wrote.** No endpoint returns it; free reads: run/phase names/descriptions, threads' first inputs (defined agents' `system`). Asking the agent to print it is a paid turn — get approval unless covered, then: "Print the workflow that you started the run with, word for word, in one code block. Do not start another run." It's the agent's copy, not a record; check phase names. **Read it before changing anything** to improve a past run; if unobtainable, label changes inference from events/threads.

**Interrupting with runs open.** Interrupt (no id, or primary) stops the agent's turn, ends no run; naming a run thread stops nothing. Stop/continue runs via `user.message` to the agent (at `budget_reached`, raise/remove budget first). Answer run-thread calls on arrival.

**While a run is open:** running runs keep the session `running`, paused don't. Archive/delete may 400 `workflow_run_open` or end the run — send neither while wanting its work; stop/wait, then act while `idle`. `sessions.update()` of `agent` 400s while any run is open. At budget runs pause (`status_idle`, reason unstated), resume on raise/remove; pauses may not stop the 24h lifetime (`timeout_error`). **Limits:** 64 concurrent threads today (not promised), 1,000 threads/run life, 24h lifetime (agent may shorten, code can't), 10 open runs/session, names 64 chars, descriptions 256.

---

## Threads

The session stream is the **primary thread**: coordinator trace plus condensed subagent activity, not every tool call. Per-thread: `client.beta.sessions.threads.*` `.list/.retrieve/.archive/.events.list/.events.stream` (HTTP `/v1/sessions/{sid}/threads[/{tid}[/archive|/events|/stream]]`).

`SessionThread`: `id`, `status` (`running|idle|rescheduling|terminated`), `agent` snapshot (advisor: `{"type": "advisor", "model": ...}`; defined agents: `inline`, no `id`/`version`/`multiagent`), `parent_thread_id` (null primary, listed), `workflow_run_id`, `archived_at`, optional `stats`/`usage`. Per-thread `usage.list_cost` doesn't sum to session total (session authoritative). Any `running` thread ⇒ session `running`. Drain thread streams breaking on `session.thread_status_idle`, checking `stop_reason`.

**One shared budget**, no per-thread caps; threads priced at served model, pause independently; `requires_action` outranks cap (`shared/managed-agents-core.md` § Session budgets).

## Multiagent events (on the session stream)

`session.thread_created` (also `workflow_run_id`), `thread_status_running/idle/rescheduled/terminated` with `session_thread_id`, `agent_name`; inspect idle `stop_reason` (`budget_reached` = shared-budget pause). `agent.thread_message_sent/_received` carry cross-thread messages. **Direction is relative to the stream's thread**: a task is `_sent` on primary, `_received` on the child.

**Previewing subagent text:** thread streams accept `event_deltas[]`, but previews are **thread-scoped**, never cross-posted. Only plain assistant text previews — reports to the coordinator never do. One accumulator per connection; exit on thread idle.

---

## Advisor

`advisor: {"type": "enabled", "model": ...}` lets the **primary thread** consult a model mid-turn. Exactly two fields (no `max_uses`/`max_tokens`/`caching`, unlike Messages `advisor_20260301`); with/without roster; never in `predefined_agents`; advice via thread events. Solo agents pair it with `subagents`/`workflows` disabled.

Default Opus 5.6 advisor is **redacted** (client sees `[{"type": "redacted"}]`; agent reads full advice). Plaintext (e.g. `claude-opus-4-8`) only if agent model ≤ `claude-opus-4-8`; Opus 5+, Sonnet 5.5+, Fable/Mythos 5.1/5.2 agents get redacted only. Fable/Mythos 5.2 agents accept only `claude-fable-5-2`/`claude-mythos-5-2` advisors. Pairing validated at save (capability floor; agent not more capable; equals OK; else 400). Name `anthropic.advisor` reserved. **Only primary consults it** — invisible to `list_agents`/`send_to_agent`, roster agents can't.

Consultations are self-terminating `anthropic.advisor` threads; advice arrives as `agent.thread_message_received` (no tool/message-sent events), possibly after advisor idle/terminated. Failed/advisor-interrupted consultations never fail the turn; session interrupt halts all, no advice. Exempt from 25 limit; billed at advisor rates; caching automatic; thinking never surfaced; clients can't send `redacted` (400). Remove via update `advisor: {"type": "disabled"}` (omit = keep); on `coordinator` type resend block without advisor entry or `"multiagent": null` if sole entry — new-type block there drops `agents` and defaults subagents/workflows on.

---

## Tool permissions and custom tools from subagent threads

Approval-paused calls (`always_ask`, undetermined `auto`) and custom tool results from subagents are **cross-posted to primary** with origin `session_thread_id`; watch only the session stream. Reply `user.tool_confirmation`/`user.custom_tool_result` by tool id — don't send `session_thread_id` back. Async: answer at each event. Run threads cross-post too; answer on arrival, not at `requires_action`. Deny unattended; never allow every `ask`.

**`auto` intent** = only primary sends (`user.message` text, `user.define_outcome` description); other session text may still influence decisions. `auto`-denied calls aren't cross-posted — child stream only; subagent keeps running.

## Interrupting and archiving threads

- `user.interrupt` without `session_thread_id` interrupts **every non-archived thread including primary**; pass the id to target one (runs: § Dynamic workflows).
- Child on `requires_action`: pending calls close with error results (`"Tool execution was interrupted before completion. Please retry."`), idle `end_turn`, no sampling. Idle `end_turn`/`budget_reached`: no-op; terminated named: 400. Self-hosted worker-failure idle: interrupt re-queues (`shared/managed-agents-self-hosted-sandboxes.md`).
- Archive requires idle, and `requires_action` counts as idle; only a running thread needs interrupting first. Run threads can't be archived while their run is open.

---

## Pitfalls

- Roster not on `sessions.create()`/`tools[]`; update coordinator, then session referencing it.
- No shared context: delegated messages/files must carry everything.
- Depth >1 validation error, even workflows disabled.
- Defaults on: `workflows`, `subagents`, `inline_agents` — write `workflows` out; no/cost-down = `{"type": "disabled"}`. Pin roster via `inline_agents: {"type": "disabled"}` under both `subagents` and `workflows`.
- Workflows need a conditional `system` run line; leave off simple agents.

## Detail Files

Open with `muse.read` when the topic comes up:

- `~/workspace/custom-skills/claude-api/managed-agents-multiagent-roster-examples.md` — Step 1–3 and full roster-declaration code. Open when writing coordinator/worker/specialist code.
- `~/workspace/custom-skills/claude-api/managed-agents-multiagent-workflows-setup.md` — workflows setup in full. Open when configuring/updating workflow agents.
- `~/workspace/custom-skills/claude-api/managed-agents-multiagent-following-runs.md` — run events, done gate, following loops. Open for client code streaming sessions with runs.
- `~/workspace/custom-skills/claude-api/managed-agents-multiagent-workflow-reading-and-interrupting.md` — reading/improving runs, interrupting, while-open, limits. Open when debugging runs or handling interrupt/archive/budget.
- `~/workspace/custom-skills/claude-api/managed-agents-multiagent-threads-and-advisor.md` — threads, events, previews, advisor, tool permissions, interrupt/archive. Open for thread/advisor client code.
