# Managed Agents - Tools & Skills

## Tools

### Server tools vs client tools

| Type | Who runs it |
|---|---|
| **Prebuilt** (`agent_toolset_20260401`) | Anthropic on the session container (`cloud`); for `self_hosted` your worker supplies/runs file/bash tools (`shared/managed-agents-self-hosted-sandboxes.md`). `web_search`/`web_fetch` always run on Anthropic's servers. Configure tools individually (`enabled`), restrict web tools by domain. |
| **MCP** (`mcp_toolset`) | Anthropic's orchestration layer, granted per server. |
| **Custom** | **You**: agent emits `agent.custom_tool_use`; check `evaluated_permission`, run if allowed, return `user.custom_tool_result` (§ Custom Tools). |

**Recommendation:** Enable the prebuilt tools via `agent_toolset_20260401` with `web_fetch` and `web_search` disabled and `auto` as the toolset's permission policy, and turn a web tool on only when the job needs it.

**Versioning:** static, versioned - tool changes ship as a new toolset version (hence `_20260401`).

### Agent Toolset

The `agent_toolset_20260401` provides eight built-in tools: `bash` (shell commands), `read` (files, including text, images, PDFs, and Jupyter notebooks), `write`, `edit` (string replacement), `glob` (file pattern matching), `grep` (regex text search), `web_fetch` (fetch a URL), and `web_search`.

**Start with the web tools off.** A bare `{type: agent_toolset_20260401}` enables all eight, and only `limited` networking restricts the web tools (§ Web search & web fetch settings below). List both in `configs` explicitly; enable only what the job needs (`web_search` to find pages, `web_fetch` to read a URL), with `allowed_domains` when sites are known and, under `limited`, the environment's `allowed_hosts` too.

### Per-Tool Configuration

Example - everything except web tools, `auto` policy (§ Permission Policies):

```json
{
  "tools": [
    {
      "type": "agent_toolset_20260401",
      "default_config": { "enabled": true, "permission_policy": { "type": "auto" } },
      "configs": [
        { "name": "web_fetch", "enabled": false },
        { "name": "web_search", "enabled": false }
      ]
    }
  ]
}
```

Fields: `type` (required, `"agent_toolset_20260401"`); `default_config` (optional, applies to all tools: `{enabled, permission_policy}`); `configs` (optional per-tool overrides `{name, type?, enabled, permission_policy}` - `name` is a tool above, `type` optional in requests since the server infers it from `name`, always present in responses; web-tool entries also accept web settings, § Web search & web fetch settings).

In typed SDKs each `configs` entry is a per-tool union member discriminated by `type` (Go/Java/C#/PHP build from per-tool types; Python/TypeScript/Ruby dicts unchanged) - detail: `../managed-agents-tools-permission-detail.md`.

To enable only specific tools, flip the default off and opt in per tool: `default_config: { "enabled": false, "permission_policy": { "type": "auto" } }` with `configs: [{ "name": "bash", "enabled": true }, { "name": "read", "enabled": true }]`.

### Permission Policies

Applies to the agent toolset, MCP toolsets, and custom tools (your app must act on the outcome for custom tools: § Custom Tools).

| Policy | Behavior |
|---|---|
| `always_allow` | Tool executes automatically (a custom tool's call goes to your application, marked `allow`). Default for the agent toolset and for custom tools. |
| `always_ask` | Session emits `session.status_idle` (`stop_reason.type: requires_action`) and pauses until you send a `user.tool_confirmation` event. Default for MCP toolsets. |
| `auto` | Server evaluates each call (tool + input + session content) and **runs, denies, or pauses it**. Neither toolset defaults to `auto` - set it explicitly; recommended for the agent toolset. Leave `mcp_toolset` at `always_ask` unless the user asks for fewer approvals (there `auto` runs third-party calls unreviewed). |

**Responding to `always_ask`** (and to `auto` calls that pause): send a `user.tool_confirmation` event with `tool_use_id` set to the **event ID** (`sevt_...`, not a `toolu_` ID) of the triggering `agent.tool_use` / `agent.mcp_tool_use` / `agent.custom_tool_use` event. Several confirmations can go in one `events` request:

```json
{ "type": "user.tool_confirmation", "tool_use_id": "sevt_abc123", "result": "allow" }
{ "type": "user.tool_confirmation", "tool_use_id": "sevt_def456", "result": "deny", "deny_message": "Read .env.example instead" }
```

Optional `deny_message` reaches the agent as the rejected result. Confirming an event whose `evaluated_permission` is not `"ask"` (including `auto`-denied calls) is a 400 - denials cannot be overridden. With async tools only the asking call waits and idle might not come (`shared/managed-agents-async-tools.md`).

#### `auto` - let the server evaluate each call

Set `{"type": "auto"}` anywhere `permission_policy` is accepted (toolset `default_config`, a `configs` entry, `mcp_toolset`, custom tool). Evaluation uses the call's input and session content so far, so two calls to the same tool can differ:

| Outcome | What happens |
|---|---|
| **Runs** | Server determined the call is safe - executes as under `always_allow`, without reaching your client (a custom tool's call reaches it marked `allow`). |
| **Denied** | Server evaluated the call as high-risk - the tool does not run. The agent receives an error tool result (`Permission to use {tool_name} has been denied.`, `is_error: true`), the session **keeps running**, and your client cannot override the denial. |
| **Pauses** | Server reached no determination - the session pauses exactly as under `always_ask`; respond with `user.tool_confirmation`. |

Typed SDKs need the release adding the `auto` type (Go 1.72.0+, Java 2.63.0+, PHP 0.48.0+, C# 12.48.0+; Python/TypeScript type-check only from that release, wire accepts regardless) - older: upgrade or use cURL/`ant`. Full example/types: `../managed-agents-tools-permission-detail.md`.

**What the evaluation trusts.** Session content is assessed, not followed as instructions - except text you post in `user.message` / `user.define_outcome` descriptions counts as *your intent* and can get a call allowed (some calls are high-risk regardless), so relayed untrusted end-user text there can allow calls: put `always_ask` on tools that end user must not run unreviewed. Tool results, webpages, MCP responses, and thread messages don't count as intent but can still influence a decision toward allowing. **`auto` is not a human checkpoint** - a call judged safe runs before any person sees it and may be irreversible; use `always_ask` where a person must review first. Detail: `../managed-agents-tools-permission-detail.md`.

#### `evaluated_permission` and `evaluation` - see how each call was evaluated

Under **any** policy, tool-use events (`agent.tool_use`/`mcp_tool_use`/`custom_tool_use`) carry `evaluated_permission` (`allow`/`ask`/`deny`; absent on some custom events) and usually an `evaluation` object naming the policy; under `auto`, `ask`/`deny` add a `reason_code` (`high_risk`/`indeterminate` - indeterminate can deny without holding, e.g. out of credits/at spend limit). Nested type always equals top-level; `reason_code` is for branching/audit, not end users. `evaluation` is absent for a tool not enabled in the session (denied unevaluated) and on pre-field events (read `allow`/`ask` as `always_allow`/`always_ask`); tolerate unknown types/codes. Custom `allow` = yours to run, not ran. Table/example: `../managed-agents-tools-permission-detail.md`.

### Web search & web fetch settings (domain filters)

Both run on Anthropic's servers in either environment type. Under `limited` networking `allowed_hosts` also applies: `web_fetch` errors on unmatched hosts, `web_search` omits their results, no hosts listed means neither returns anything, and a host added for them is also sandbox-open. `unrestricted`/self-hosted don't limit them (`shared/managed-agents-environments.md`). Environment-independent control: `allowed_domains` **or** `blocked_domains` (never both) on the tool's `configs` entry, each tool its own list.

The organization's Console **Capabilities** web settings (`https://platform.claude.com/settings/capabilities`) also apply: an admin-disabled tool returns an error result and the session continues, and org domain restrictions intersect with the tool's own list (full rules: `shared/live-sources.md`).

Per-tool settings beyond `enabled`: `allowed_domains` / `blocked_domains` (1-64 plain hostnames per list, subdomains covered; IPs, bare TLDs, single-label and `localhost`-style names rejected; a path suffix is allowed only on `web_search`), `max_content_tokens` (`web_fetch` only - positive-integer cap on fetched *text*; binary content such as PDFs is not capped), and `user_location` (`web_search` only - approximate city/region/country/timezone, at least one field). A `web_fetch` call outside its list returns an error result naming `url_not_allowed`; `web_search` silently omits out-of-list results. Domain lists layer across multiagent threads and can only narrow, never widen. Full validation rules, run-time behavior, session re-checks, multiagent layering, and differences from the Messages API web tools: `../managed-agents-tools-web-detail.md`.

### Custom Tools (Client-Side)

Custom tools run in **your application**: (1) session emits `agent.custom_tool_use`; (2) check `evaluated_permission` - `ask`: send `user.tool_confirmation`; run only on `allow` or your approval, then send `user.custom_tool_result`; never run or answer a `deny`. On Bedrock / self-hosted Managed Agents servers, set `permission_policy` on at least one custom tool or events carry no `evaluated_permission`. (3) Session continues once blocking calls resolve (async may stay `running`: `shared/managed-agents-async-tools.md`).

**Permission policy** sits beside `input_schema` (`always_allow` default, `always_ask`, `auto`). **Recommendation:** `auto` on each new custom tool whose client follows step 2; `always_ask` where a person must approve, effects can't be undone, or relayed end-user text alone shouldn't trigger it. `auto` judges by name/description - describe what the tool changes. Leave existing tools' policies unless asked.

**Client-loop traps** (detail: `../managed-agents-tools-custom-detail.md`): after approving, a production client should run the tool only once the server echoes the `allow` (an interrupt-closed call's confirmation returns 200 with no echo - skip closed calls); on reconnect, `stop_reason.event_ids` on the latest idle lists calls to answer, and an already-approved call still shows `ask` (check events, send only its result); **upgrade the SDK** before setting `auto`/`always_ask` on a runner/worker-served tool - an older runner can run even a denied call; updates replace `tools`, so resend each custom tool's `permission_policy` or it silently resets to the default (compare only fields you set when deciding whether an update is needed).

**Python/TypeScript/Go SDK session tool runner** (`{lang}/managed-agents/README.md`) runs calls for you (skips denied/closed, serves subagents, reconnects/retries; your loop still answers `ask`). Give it every custom tool this client answers, never the agent toolset on cloud (sandbox commands would run locally). 325s per call (Go `ToolTimeout`), serial unless `max_concurrent_calls` raised, acts on first confirmation from anyone (keep API credentials out of agent reach), reruns after process death (idempotent tools). Use it when no approval needed; otherwise/longer/other languages: reference loop in Python/TypeScript README; workflow runs: `shared/managed-agents-multiagent.md`.

A custom tool's name can't start with `mcp__` or `ant__` or match a built-in agent tool's name (400); an agent that already stores an `ant__` tool accepts only an update that sends `tools` without it, and a new session that would run with such a tool is refused (400).

Example: `{"tools": [{"type": "custom", "name": "get_weather", "description": "Fetch current weather for a city.", "input_schema": {"type": "object", "properties": {"city": {"type": "string"}}, "required": ["city"]}, "permission_policy": {"type": "auto"}}]}`.

### MCP Servers

MCP servers expose third-party capabilities (Asana, GitHub, Linear). **Split configuration:** agent creation declares servers (`type: "url"`, unique `name`, Streamable HTTP `url`, no auth field); the **vault** holds OAuth credentials, attached via `vault_ids` at session create - secrets stay out of agent definitions, matched to servers by URL.

```json
{
  "mcp_servers": [{ "type": "url", "name": "linear", "url": "https://mcp.linear.app/mcp" }],
  "tools": [{ "type": "mcp_toolset", "mcp_server_name": "linear" }]
}
```

Session side adds `"vault_ids": ["vlt_abc123"]` beside `agent`/`environment_id`.

> Tips: `mcp_toolset` accepts `default_config: {enabled: false}` + `configs: [{name, enabled: true}]` as an allowlist; MCP `configs` entries take **only** `name` (bare tool name), `enabled`, `permission_policy` - no `type`, no web settings. `sessions.update()` can replace `agent.tools`/`agent.mcp_servers` while `idle` (session-local; `vault_ids` create-only; `shared/managed-agents-core.md`).

**Large outputs** over **100,000 characters (~25,000 tokens)** are offloaded to a sandbox file automatically (truncated preview + path; `read` for full) - threshold in characters, applies to built-in and MCP tools, no configuration. **Invalid vault credentials don't block session creation**: a `session.error` describes the MCP auth failure and auth retries on the next idle->running transition.

> Warning: **MCP auth tokens != REST API tokens.** Hosted MCP servers typically require **OAuth bearer tokens**; e.g. a Notion `ntn_` REST token will **not** work as a vault credential for the Notion MCP server.

### Vaults - the credential store

**Vaults** store credentials Anthropic manages. Two categories:

- **MCP credentials** (`mcp_oauth`, `static_bearer`), keyed by `mcp_server_url`, injected when the agent connects to that URL - the only way to authenticate MCP servers. Matching normalized (scheme/host lowercased, default port/trailing slash stripped); different path/subdomain/non-default port breaks it; no match = unauthenticated attempt. `mcp_oauth` auto-refreshes via the OAuth `refresh_token` grant.
- **Environment variables** (`environment_variable`), keyed by `secret_name`: the sandbox sees an opaque placeholder, the real secret is substituted at egress. For CLIs/SDKs/`curl` from `bash`, as long as the client sends the secret verbatim (caveats in the detail file).

Secret fields (`token`, `access_token`, `refresh_token`, `client_secret`, `secret_value`) are write-only, never returned.

#### Credentials and the sandbox

Vault credentials **are never placed in the sandbox** - sandbox code can't read one even under prompt injection, unless a service sends it back (responses unredacted; allow only trusted hosts). Anthropic-side proxies inject after egress: MCP proxy, git proxy (`github_repository` token), env-var placeholder substitution for allowed hosts in **headers/body only**, never URL path - path-secret endpoints (Slack webhooks) can't be vaulted; use header auth (`chat.postMessage` bot token).

**When vaults don't fit** (self-hosted: `environment_variable` unsupported), **use a custom tool**: your orchestrator holds the credential, executes the allowed call, returns `user.custom_tool_result` - no public endpoint, sandbox never sees the secret (`shared/managed-agents-client-patterns.md` Pattern 9).

**Never put API keys in system prompt/user messages** - they persist in event history.

**Flow:** `client.beta.vaults.create(...)` (one per tenant/user or shared) -> `vaults.credentials.create(...)` -> `vault_ids` on session create; Anthropic auto-refreshes OAuth and substitutes at runtime. Credential shapes, `injection_location`, two-networking-layers rule, and client caveats (format validation, signing, token exchange): `../managed-agents-tools-vault-detail.md`.

**Constraints:** key (`mcp_server_url`/`secret_name`) unique among active credentials per vault (409) and immutable - secret values, `display_name`, `injection_location` update in place; changing the key, `token_endpoint`, or `client_id` means archive (purges secret, frees key) + recreate. **Max 20 credentials per vault**, not validated until runtime (invalid surfaces in-session, doesn't block it). Workspace-scoped: developer+ role can create/read metadata/attach; `vault_ids` create-only.

---

## Skills

Skills are reusable, filesystem-based domain expertise (workflows, context, best practices) that load on-demand - unlike prompts, no repeated guidance per conversation. They reach the agent **attached** via the agent's `skills` array or **loaded from a GitHub repository** mounted on the session (§ below), and are used automatically when relevant: **pre-built Anthropic skills** (PowerPoint/Excel/Word/PDF, by name e.g. `xlsx`) or **custom skills** (your org's, via Skills API, by `skill_id` + optional `version`).

**Max 500 skills per session, counted once across all its agents.** Agent creation uses `managed-agents-2026-04-01`; the Skills API is out of beta, no beta header.

### Enabling skills on a session

Attach on the agent: `skills=[{"type": "anthropic", "skill_id": "xlsx"}, {"type": "custom", "skill_id": "skill_abc123", "version": "latest"}]` in `client.beta.agents.create(name=..., model=..., system=..., skills=...)`.

**Skill reference fields:** `type` is `"anthropic"` (with `skill_id` as the skill name: `"xlsx"`, `"docx"`, `"pptx"`, `"pdf"`) or `"custom"` (with `skill_id` from the Skills API, e.g. `"skill_abc123"`). `version` (`"latest"` or a specific version number) is optional on **both** kinds and defaults to `"latest"` - it is not custom-skill-only.

### Skills from a GitHub repository

A mounted `github_repository`'s root `.claude/skills` is scanned at session start; the agent sees each skill's name/description/path and reads `SKILL.md` (+scripts/resources) on a match. **Only `.claude/skills/<skill-name>/`, one level deep at repo root, is discoverable** - not bare `SKILL.md`, deeper nesting, `skills/` outside `.claude`, or package-subdir `.claude/skills` (may surface when reading that subtree). Same format as uploaded skills.

> Warning: **Repository skills are agent instructions - part of your trust boundary.** Anyone who can commit (merged external PR, compromised dependency) can edit `.claude/skills/`, loaded with no review where `bash`/`web_fetch` give injected instructions capability. Mount only trusted repos; audit first.

**Cloud only; scanned once at session start** from checked-out state (mid-session commits/repos not picked up). Same-name repo/attached/other-repo skills coexist, each with its own path.

### Skills API

| Operation | Method | Path |
|---|---|---|
| Create / List Skill | `POST` / `GET` | `/v1/skills` |
| Get / Delete Skill | `GET` / `DELETE` | `/v1/skills/{id}` |
| Create / List Version | `POST` / `GET` | `/v1/skills/{id}/versions` |
| Get / Delete Version | `GET` / `DELETE` | `/v1/skills/{id}/versions/{version}` |

## Detail Files

Detail files live one level up, in the skill root. Open with `muse.read` when the topic comes up:

- `../managed-agents-tools-permission-detail.md` - typed-SDK `configs`/`auto` construction, minimum versions, full example, `evaluated_permission`/`evaluation` table, what evaluation trusts.
- `../managed-agents-tools-web-detail.md` - web settings fields/example, org restrictions, domain validation (400s), `url_not_allowed`, session re-check fix, multiagent layering, vs Messages API web tools.
- `../managed-agents-tools-custom-detail.md` - approval echo vs interrupt-closed calls, reconnecting to a paused session, SDK runner limits.
- `../managed-agents-tools-vault-detail.md` - credential shapes, `injection_location`, Console-vs-API defaults, two networking layers, substitution caveats, constraints, scoping.
