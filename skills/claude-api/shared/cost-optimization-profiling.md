# Cost Optimization — Profiling and Ranking Detail

Detail for `cost-optimization.md` Step 1. Open when measuring with the Usage and Cost Analytics API, estimating from code, deriving realized rates after a failed pricing fetch, or sizing/ranking lever ceilings.

## Measure: Usage and Cost Analytics API (preferred)

If the user has a credential for the **Usage and Cost Analytics API** (which one depends on organization type and platform: `admin-api.md` -> Usage and Cost Analytics; individual accounts have none), pull real numbers instead of estimating. These are report reads, not model calls — no tokens consumed. Read `admin-api.md` -> Usage and Cost Analytics before the first query: its date limits, row paging, and empty-result rules shape every read. Full parameters and response schemas: the **Usage and Cost Analytics API** URL in `live-sources.md`.

- **Token profile**: `GET /v1/organizations/analytics/usage` with `group_by[]=model`, `time_bucket_width=1d`, `starting_at`/`ending_at` on UTC midnights, `limit=1000` (omit bucket width for one row per model over the whole range; other dimensions include `api_key_id`, `workspace_id`, `service_tier`, `context_window`). Each row splits into `uncached_input_tokens`, `cache_read_input_tokens`, `cache_creation.ephemeral_5m_input_tokens` / `ephemeral_1h_input_tokens`, and `output_tokens`.
- **Dollar profile**: `GET /v1/organizations/analytics/cost` over the same range, `group_by[]=model`, `group_by[]=cost_type`, `group_by[]=token_type`, summing `amount` (cents; what it includes: Cost fields in `admin-api.md`). `token_type` shows the cache split in dollars; add `service_tier` to see what already batches. `web_search`, `code_execution`, and `session_usage` return as their own `cost_type` rows.
- **Platform caveats**: on Claude Platform on AWS each request covers one region's workspaces — query every region the code uses and add them up. A Claude Enterprise organization can't split by API key, workspace, or service tier, so per-key/per-workspace/batch-share reads don't apply, and on a seat-based plan both endpoints reflect usage credits only. The Usage and Cost Analytics page does not list Amazon Bedrock, Vertex AI, or Microsoft Foundry traffic: if the code targets one of those, do not assume these reports cover it — ask whether that traffic shows up in an organization whose usage reports the user has a credential for, otherwise profile from the application's logged `usage` objects or the platform's own billing view.

The measured profile answers directly: real cache hit rate (`cache_read_input_tokens` against uncached input), how much traffic already rides the batch tier, input/output balance, and where spend concentrates by model, key, and workspace.

**Check the measured footprint plausibly matches the audited code** (same models, believable order of magnitude): the report covers the whole organization, and a key shared across projects blends traffic, making per-project reads — including post-cutover confirmation — unattributable. On a mismatch, reconcile against the code estimate; narrow both endpoints with `products[]` (`messages_api`, `message_batches_api`, `managed_agents_api`; org figures also include Claude Code and Console use) and `api_key_ids[]` / `workspace_ids[]` where separation exists; recommend per-project keys or workspaces as a measurement prerequisite where it doesn't. A `products[]` filter keeps only rows attributed to those products — rows with no product and traffic attributed to a different product are left out, so check the filtered total against an unfiltered one. Optimization effort follows the audited scope's spend, not the org blend.

## Deriving realized rates when the Pricing fetch fails

With Step 1's usage and cost reports, divide `GET /v1/organizations/analytics/cost` amounts (cents) by `/usage`'s matching token counts over the same range, both ends on UTC midnights and `ending_at` at or before the earlier of the `data_refreshed_at` values the two endpoints returned. Group both reads by `model` and `service_tier`, plus `context_window`, `speed`, and `inference_geo` where prices differ by them. Group `/cost` also by `token_type`; each value names the matching `/usage` field. Drop `priority` rows: their token cost reads zero. On seat-based Claude Enterprise plans both endpoints reflect usage credits only; ask the user for rates if you can't derive them. For a model whose prices change with prompt length (the Pricing page's long-context pricing), check the derived rate against the Pricing page before using it. Without those reports, ask the user for current rates. For measured expectations, size in relative buckets with no figures. Only if none of this is available and the user still wants a number may one appear, labeled "unverified — from memory" everywhere it appears.

## Estimate from the code

Without reports — and even with them, for structural facts no usage report shows — read the request-building code. Per-model defaults, parameter support, and per-platform feature availability change across releases: for any "what happens when `thinking`/`effort` is omitted", "does this model accept `effort` / what levels", or "is this feature available on Bedrock/Vertex/Foundry" question, read ../SKILL.md -> Thinking & Effort, `models.md`, or `platform-availability.md` (or the live Models API) — never assume, never encode the answer in the guide.

- **Prefix**: size of system prompt and tool schemas; anything dynamic (timestamps, request IDs) interpolated?
- **Reference material**: documentation/manual inlined into every request?
- **Tools**: schema tokens; does every request need every tool?
- **Loop**: turns deep; bulky tool results accumulating?
- **Dynamic workflows** (Managed Agents): does the agent start workflow runs? The workflow it writes starts agents that spend tokens — read it before changing the agent or user's code (reading it is a paid model call, under the standing approval rule; `managed-agents-multiagent.md` § Dynamic workflows -> Reading the workflow the agent wrote).
- **Media**: images/PDFs/large files at full size?
- **Output**: visible response length; `max_tokens` setting?
- **Model and effort**: which, and was either swept against an eval? Look up omitted defaults (../SKILL.md -> Thinking & Effort) — an unset default that runs thinking is a hidden output-token line item, and because default effort differs by model, unset `effort` can run a level higher or lower after a model change. Note whether the model is a generation or two behind the current one in its tier (moving up is a lever, § 2.7 of the main guide).
- **Caching**: existing `cache_control` breakpoints; what `cache_read_input_tokens` / `cache_creation_input_tokens` show in practice?
- **Latency tolerance**: user waiting on every response, or can some work batch?
- **Price modifiers**: `speed`, `inference_geo`, or another premium parameter (rates: Pricing URL in `live-sources.md`)? If a meaningful share of responses end `stop_reason: "refusal"`, size that separately — some refusals are billed (`model-migration.md` -> `refusal` stop reason). Token counts show neither.

## App usage logs and cache-hit estimation

Before ranking on estimates, ask whether the application already logs `response.usage` per request; if so, a representative day turns cache hit rate, input/output split, and thinking spend from guesses into measurements at zero API cost, and decides the ranking quote tier. Sharpeners: `usage.output_tokens_details.thinking_tokens` meters thinking directly; a server-side step such as compaction itemizes under `usage.iterations` — sum iterations rather than reading top-level counts alone. If usage isn't logged, adding it is itself a free-win diff.

Estimating cache hit rate without usage data: if request timestamps are logged, simulate the TTL walk — sort timestamps, count a hit whenever the gap to the previous request is <= TTL (reads refresh the entry), run for each cache TTL the platform offers (`prompt-caching.md`); the difference between durations is the longer-TTL lever's ceiling on real traffic. If only aggregate volume is known, approximate Poisson arrivals: hit rate ~ `1 - e^(-lambda·TTL)`, lambda = requests/second. Either beats comparing average gap to TTL, which ignores burstiness.

## Rank the levers: ceilings

Quote size by data available — an estimate and a measurement must not look the same:

| Data available | Quote each ceiling as |
|---|---|
| Usage and cost reports | **Dollar range**, labeled `measured` |
| App-side `usage` logs, or user-reported bill total only | **% of current bill**, dollars only parenthetical "(~ $Y at your reported $X/mo)" — the % is the claim |
| Neither (pure code read) | **Relative buckets** — largest / medium / small, or order-of-magnitude band — no specific figures |

Before sizing, drop levers the target platform doesn't support (`platform-availability.md` is the single source of truth; do not assume first-party availability carries to Bedrock, Vertex, Foundry, Claude Platform on AWS, or Claude Models on Google Cloud (Anthropic managed)). List dropped levers under "skipped" with the availability reason.

Size each applicable lever from measured/estimated spend components and the Cost Optimization page fetched in Step 0 (fetch failed: relative bucket):

- **Caching ceiling**: spend on input shared and byte-stable across requests — the would-be prefix — re-billed at the model's cache-read rate (a model-varying fraction of base input; Pricing URL in `live-sources.md`; `prompt-caching.md` § API reference has break-even arithmetic). Blend measured `uncached_input_tokens` with the code profile: unique per-request payload can never cache, so a mostly-payload or already-well-cached workload has an honestly small ceiling. Sanity-bound against the published agent-loop range (several-fold reduction at high hit rates; current figures on the Cost Optimization page).
- **Batch ceiling**: 50% of spend on standard-tier traffic no one is waiting on. The model-grouped profile can't see that split — segment first: group by `service_tier` for what already batches, finer `time_bucket_width` to spot scheduled spikes, ask the user which traffic can wait.
- **Input-hygiene ceiling**: share of input spend on reference material, tool schemas, or oversized media the § 2.2 levers would remove or defer.
- **Effort/model ceiling**: published tradeoff curves (Cost Optimization page) applied to the biggest spend concentrations, as a range — quality cost unknown until the eval runs.

Ceilings claiming the same tokens (caching an inlined document vs deleting it) are mutually exclusive: compute each unconditionally, rank, then deflate each for overlap with levers above it, so the shortlist never sums past the bill.

Present the ranked shortlist with profile evidence per number, labeled ranked by savings ceiling, not application order. Say where the list stops: a lever whose ceiling is a small fraction of the bill — or wouldn't repay the approved runs and effort to validate it — doesn't earn an eval cycle, and most levers won't earn a place on any given workload. On a small bill the honest shortlist may be empty: "nothing here is worth changing" is a successful finding. Expected savings are planning numbers; Step 3 measurements are the results.
