# Cost Optimization - Cutting Spend per Completed Task

> **If you arrived via `/claude-api cost-optimize`:** this is the right file. Execute the steps below in order rather than summarizing the guide back to the user - presenting the profile, the ranked plan, and the findings IS part of the execution. Start with Step 0, finish with Step 4's two deliverables: the cost profile and the changes.

Optimize **cost per completed task, not per token**: a pricier model finishing in fewer turns can be cheaper; a failing cheap model bills tokens, retry, and downstream costs.

- **Free wins first** - prompt caching (stays on permanently), input hygiene including a prompt audit, loop hygiene, output hygiene, batch processing. They lower spend without lowering quality.
- **Tradeoffs last** - budgets, effort, model choice, multi-model architectures. Each exchanges cost for intelligence; overshooting costs quality free wins never touch.

`prompt-audit` (`shared/prompt-audit.md`) audits prompts, skills, and tool descriptions alone; this holistic pass runs it as a § 2.2 sub-lever. With an eval, levers become a hillclimb (Step 3). If response time is the constraint, see `latency-optimize` (`shared/latency-optimization.md`); several levers here add latency (batch above all), so report seconds beside dollars when both matter.

Measured expectations are directional (Anthropic's published runs; sources at end); per-model figures live on those pages and change per release. Fetching Pricing and Cost Optimization is required (Step 0); a fetched page wins over quotes here. Preserved thinking governs history-edit validity (§ 2.1), over cost-guide/cookbook prune recipes.

## Step 0: Scope, quality bar, baseline

Establish all three first, from request/repository or the user. Interactive by design: missing context or real spend is worked through with the user, not assumed. State all three atop the report (baseline may read "pending Step 1").

1. **Scope.** Named files/directories, else every Claude API call site (request builders, agent loops, batch jobs). Distinct traffic classes (interactive path vs nightly job) are profiled, ranked, and validated separately - never blend cost per task across classes. **Establish the platform** (first-party, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Bedrock, Vertex, Foundry); availability filters which levers exist.
2. **Quality bar.** Find the eval/tests/outcome checks. None: say so prominently (savings can't be told from regressions), proceed with free wins, mark every tradeoff "needs an eval before applying", ask what check the user can provide. An eval validates only the class it covers. Manual review gates free wins, never a tradeoff.
3. **Baseline cost per task**, cheapest honest number first:
   - **History, free**: Step 1 reports supply dollars; the per-task denominator comes from the user or app logs. Or roll up logged `usage` per task, not per request: regular input, cache writes (1.25x input 5-minute, 2x 1-hour), cache reads (model-varying fraction of input), output - multipliers from the fetched pricing page, not memory.
   - **Baseline run, paid**: eval, or replay of representative real requests. State expected cost from Step 1 estimates and live pricing ("estimated - pending Step 1" acceptable at first) and **get approval before running**. Declined: estimate from code/Console bill, label estimate, continue.

**Fetch before you size.** Before any dollar amount, multiplier, or published figure enters report or code, fetch **Pricing** (rates/multipliers) and **Cost Optimization** (measured expectations, starting-model recommendation) rows from `shared/live-sources.md`, both in one turn. If a shortlisted lever edits history, `system`, or `tools` (§ 2.2, § 2.3, model switch), also fetch Preserved thinking (URL § 2.1) before proposing its diff. Record pages fetched and dates; cite the page beside each figure. Remembered rates are not a source. Fetch failure: say so; deriving realized rates, asking the user, and relative-bucket sizing are in the profiling detail file. A memory figure appears only if the user insists, labeled "unverified - from memory" everywhere.

Token counting: `shared/token-counting.md`. Check estimates against any known bill (divergence = missed history growth).

## Step 1: Profile where the tokens go

Measure if access allows; else read the code. Workload shape decides what pays. Endpoints, platform caveats, code checklist, cache-hit estimation, and ceiling arithmetic: `shared/cost-optimization-profiling.md` - open before profiling or ranking.

- **Measure (preferred)**: Usage and Cost Analytics API if the user has a credential (individual accounts have none; read `shared/admin-api.md` -> Usage and Cost Analytics first). Report reads consume no tokens. It answers cache hit rate, batch share, input/output balance, concentration by model/key/workspace. **Check the footprint matches the audited code** - reports are org-wide and shared keys blend projects; narrow with `products[]`/`api_key_ids[]`/`workspace_ids[]` where possible, recommend per-project keys/workspaces where not. Don't assume coverage of Bedrock/Vertex/Foundry traffic.
- **Estimate from code** otherwise, and for structure no report shows (checklist in profiling file): prefix, reference material, schemas, loop, workflows, media, output, model/effort defaults, caching, latency tolerance, premium modifiers, billed refusals. Defaults/support/availability come from SKILL.md, `shared/models.md`, `shared/platform-availability.md` - never assumed or encoded here.
- **Ask for app usage logs before ranking on estimates.** A representative day of logged `response.usage` makes hit rate, input/output split, and thinking spend measured at zero API cost. No logging yet: adding it is a free-win diff.

**Rank before touching code**, quoting ceilings in the unit data supports: reports -> **dollar range** labeled `measured`; usage logs or reported bill only -> **% of current bill** (dollars parenthetical from the user's total); neither -> **relative buckets**, no figures. Drop platform-unsupported levers before sizing (`shared/platform-availability.md` is truth), listed under "skipped" with reason. Overlapping ceilings: compute unconditionally, rank, deflate for overlap above, never sum past the bill. Label the shortlist **ranked by savings ceiling, not application order**, with evidence, and say where it stops - small ceilings don't earn an eval cycle, most levers won't fit a given workload (map in levers detail file), and on a small bill an empty shortlist ("nothing here is worth changing") is a successful finding. Expected savings are planning numbers; Step 3 is results.

## Step 2: Work the levers in order

Free wins apply directly only when edits were requested (bare subcommand: propose). Tradeoffs (2.6+) are presented with measured quality cost and applied only on explicit acceptance - never trade accuracy silently. Every model run needs approval with expected cost, or a Step 3 measurement budget covering it. Confirm multipliers against Pricing before sizing; cache-read rate is model-varying and not quoted here.

### 2.1 Prompt caching - first, stays on

Agentic turns resend the whole growing conversation, so cost grows roughly with the square of turn count; caching reprices cached content to the cache-read rate, a small fraction of input. Largest lever measured - several-fold agent-loop cut at high hit rates.

Read `shared/prompt-caching.md` and follow it; don't improvise `cache_control`. Breakers, append-only forms, preserved-thinking exposure, verification, probe: levers detail file § 2.1, open before a caching diff.

- **Explicit static-prefix breakpoint** when many independent conversations share it or layers change at different rates; automatic caching amortizes only within one conversation. Robust shape: explicit static breakpoint plus automatic tail.
- **1-hour duration** when loops wait on humans: 2x writes vs 1.25x, pays only via prevented misses, loses on gaps over an hour. Judge by start-to-start gap distribution; `max_tokens: 0` keep-alive can beat it for pauses well under an hour.
- **Audit breakers**: dynamic content above a breakpoint; mid-task changes to `thinking`, top-level `effort`, structured-output format, `speed`, task budget; context-editing passes; dropped thinking blocks; mid-conversation model switch. Prefer append-only forms (mid-conversation system message, `tool_addition`/`tool_removal`, `clear_at`) over editing `system`/`tools`; make wanted model/effort changes where cache already breaks.
- **Preserved-thinking models**: editing `system`, `tools`, or earlier messages breaks earlier reasoning and cache. Keep `system`/`tools` fixed per session, `messages` append-only, prefix changes for new conversations only where possible. Which models check, and rejection vs opt-in dropping, change per release: read `https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks.md`; fix harnesses via `preserved-thinking-migration` (`shared/preserved-thinking-migration.md`).
- **Verify from usage**, re-verify after prompt-assembly changes: warmed-up `cache_read_input_tokens` should dominate input, creation roughly one turn. Unique payload and concurrent-batch misses aren't breakers. Localize via cache diagnostics where available, else payload-diff; no history, ship a byte-identical twice-sent probe (approval applies).

### 2.2 Input tokens - progressive disclosure

Send what the task needs; let the model fetch the rest (sub-levers/skip-whens: levers detail § 2.2): reference doc behind tool/skill, delete tool recaps, tool search past ~10K schema tokens, downscale media, Files API + code execution, dynamic filtering, dedupe search passages, programmatic tool calling, narrow accessors, token-count gate. **Prompt text**: run `prompt-audit` here - older-model prompts make newer models over-work. Skip only if small and recently audited.

**Caveat**: smaller prefix isn't automatically cheaper - deferral can cost discovery turns. Validate on the eval. `system`/`tools` edits go to new conversations only where possible, else report in-flight cost (§ 2.1). Up-front `defer_loading` stays valid.

### 2.3 Agent-loop hygiene

Only for deep loops with bulky accumulating results; short loops: pure overhead. Detail: levers file § 2.3.

- **Context editing is a window tool, not savings** - clearing rewrites cache and measured costlier than it saved. Trigger high, few large batches (`clear_at_least`); server-side form is safe on preserved-thinking models.
- **Compaction** pays only in long sessions (roughly a third off long run, nothing short). Custom `instructions` replaces the default summary prompt; summarization is billed.
- **Client-side pruning** of earlier turns is gated on preserved-thinking models (invalidates later thinking, no workaround): size before first send, clear server-side. Elsewhere keep the array byte-identical between prunes.
- **Subagents** absorb self-contained bulky steps, return one line, optionally cheaper model; skip if the decider needs intermediates; fresh unshared prefix.

### 2.4 Output tokens

- **`max_tokens` is a backstop, not a tuning knob** - unseen by the model, hitting it truncates; tight caps cut solves proportionally, not cost per solve. Set 64,000 for agentic work (`xhigh`/`max` starting point; up to model maximum in `shared/models.md` if cut-off is costly), stream large responses, treat `stop_reason: "max_tokens"` as failure, not same-cap retry. A model Effort-page value (**Effort Parameter** URL) replaces 64,000.
- Shorten visible output via exact shape, ideally an example. Shorten reasoning via effort (§ 2.6), not `max_tokens` or unchecked thinking-off (some models 400 on disabled/budgeted `thinking`; SKILL.md -> Thinking & Effort). Always-on thinking: effort is the main control; migrating there can raise output billing.
- Stop-sequence sentinel for early exit when the model cannot proceed (e.g. `<CANNOT_REVIEW>`).

### 2.5 Batch processing

50% off **every token including cache reads/writes**. Second-largest free lever for unattended work (evals, backfills, scheduled jobs). Async within 24 hours - expiry, not SLA; user-facing stays synchronous. Single-shot, no tool loop; flattening by pre-fetching can reach ~half interactive cost but changes reasoning, and concurrent-batch cache hits are best-effort. Not for Managed Agents sessions (**Batch Processing** URL).

### 2.6 Effort and budgets - first tradeoffs

Every lever here trades capability for cost; sweep on the eval, one change at a time. Mechanics and expectations: tradeoffs detail § 2.6, open before a sweep.

- **Sweep effort before model** (where exposed; only levels accepted with the sent `thinking` setting). Separate session per level - mid-session top-level effort change invalidates cache. Cells identical except `output_config.effort`; include a hard case; gate side effects (scratch/stubs); read curve flat/steep/mixed (mixed flips feed the next levers). Per-workload and per-model: re-sweep after migration/prompt/workload change, from the new default. Directionally research curves are nearly flat, long coding trades a few points per step, hard work doesn't automatically need high effort. Current curves: Cost Optimization URL.
- **Re-run failures higher** with a failure signal (tests/checker/validator): all-low plus failure re-runs held or beat all-high pass rate for a little over half the cost. Count checker and doubled failure wall-clock.
- **Vary effort between user turns** on mixed curves via per-message form keeping cache where accepted (**Per-message Effort** URL). The hard-turn decider (task type or classifier) costs and errs; count both.
- **Show elapsed time / say time matters** when wall-clock matters: sooner, cheaper, small score cost. Append clock as new message, never rewrite `system`.
- **Task budgets**: model paces itself; start at 99th percentile of unbudgeted per-task spend, test up/down, verify adherence (advisory). Set once, first request; mid-task change invalidates cache. Beta, not all models (SKILL.md -> Task Budgets).
- **Backstops** cap damage, don't save per task: Managed Agents session budget, workspace/organization spend limits.

### 2.7 Model selection - last

It sets the intelligence ceiling, so it follows every lever that doesn't. Exception: with an eval, hillclimb (`shared/evals/cost-hillclimb.md`) walks model x effort early; without one, a swap is the riskiest change and stays last. Evidence and multi-model shapes: tradeoffs detail § 2.7.

- **Upgrade before step-down**: a generation or two behind its tier, the model string may be cheapest, often new model at lower effort - not guaranteed (published newer-model runs include costlier per solved task, and cheaper but lower-scoring), so measure. Still a migration: `migrate`, re-audit prompt, re-sweep effort from new default.
- **Price cost per completed task on own traffic**, including larger model at reduced effort; token prices don't predict ranking. Starting recommendation/comparisons: Cost Optimization URL; rates: Pricing.
- **Price the tail**: hardest tenth decides the bill, via failures and expensive successes alike.
- **Step down one notch**: sweep effort, if `low` passes drop one tier, confirm target supports sent parameters/`thinking`, reset to its default effort, re-sweep. No cheaper tier: say exhausted. Switch between conversations only.
- **Two models, exactly two measured shapes**: advisor (cheap executor consults frontier; needs wide gap, surviving consult rate, cheap gating signal - sweep effort and price stronger model alone first) and orchestrator (frontier plans, cheap workers do bulk independent pieces; dependent/single-context work favors coordinator alone at lower effort). Architecture changes; validate as such.

## Step 3: Apply, measure, keep or revert

Ranking decides inclusion and eval budget; **apply in § 2 order**, one lever per diff. Measure against the previous kept configuration (baseline first lever only), pass rate and cost per task together. Saves money but gives back accuracy: revert, record why. Path no eval covers: free win cost-only and said so; tradeoff unapplied. Detail and minimal eval recipe: tradeoffs file, Step 3.

- **Measurement budget once**, total runs/cost approved; no per-run approval inside it. Live shadow-run roughly doubles spend: own approval.
- **Never decide on a one-case swing.** Repeat trials past noise; ~50 cases, >=5 trials/configuration for cutover, smaller evals per-lever with repeats. Caching validation needs warm cache: sequential, measure from second request.
- **No outcome check**: free wins cost-only or proposals, tradeoffs unapplied with published expectations, manual spot-check offered (gates free wins only). Cost-only effort matrix, outputs side by side, still worth offering. State the mode; invent no grader. Missing usage logging: adding it is a free-win diff.
- **Minimal eval**: ~20-30 frozen real requests; cheapest judgment (golden, rubric, checker, or model judge as approved spend); runner records output + `response.usage` per config; estimate and approve cost first.
- Decide keep/revert locally. Shadow winner pre-cutover, keep eval running after, confirm savings post-cutover only where attributable, same API/buckets/refreshed data both sides. Most levers won't fit. Plot score vs cost per task; cutover reads the Pareto frontier.

## Step 4: Deliverables

1. **Cost profile and plan**: Step 0 assumptions, Step 1 profile, chosen levers with measured expectations, skipped levers and why. Shortlist labeled ranked by savings ceiling, not application order.
2. **Changes**: one diff per lever - applied and measured (expected vs measured cost per task, pass rate held or not) where runs were approved; proposals with expected savings and published quality cost where not, or where a tradeoff needs an eval. Nothing cleared the floor: "no changes recommended", plainly - a successful outcome, not a manufactured lever.

**Report skeleton**: Scope/quality/baseline/platform/pages fetched with dates; Token profile; Ranked shortlist (`Lever | Type (free win/tradeoff) | Savings ceiling | Data source (measured/usage logs/code estimate)`, captioned "ranked by savings ceiling, not application order"); Proposed changes in § 2 order, tagged *applied and measured* / *proposed* / *needs an eval*; Levers skipped and why (including platform); Next step/approvals (measurement budget; eval prerequisite - `/claude-api build-eval` for fuller than minimal, or `/claude-api hillclimb` goal "Cut cost per request" with an eval; or "no changes recommended").

## Sources and live references

- **Optimizing for cost and intelligence** - Cost Optimization URL in `shared/live-sources.md` (required fetch).
- Cookbook **Cost optimization on the Claude API** (`https://platform.claude.com/cookbook/cost-optimization-cost-optimization`) - runnable worked example.
- **Usage and Cost Analytics API** docs - URL in `shared/live-sources.md`, schemas on linked reference pages.
- Prices: **Pricing** URL in `shared/live-sources.md`, never remembered.
- **Preserved thinking** (URL § 2.1) - required for any history/`system`/`tools` lever.

## Detail Files

Open each with `muse.read` at its step.

- `shared/cost-optimization-profiling.md` — Step 1: analytics endpoints/caveats, footprint reconciliation, realized-rate derivation, code checklist, usage logs, cache-hit estimation, ranking ceilings. Open before profiling/sizing.
- `shared/cost-optimization-levers.md` — § 2.1-2.3: cache-breakers, append-only forms, preserved-thinking, verification/probe; all § 2.2 sub-levers with skip-whens; loop hygiene; workload-shape map. Open before a caching/input/loop diff.
- `shared/cost-optimization-tradeoffs.md` — § 2.6-2.7, Step 3: sweep mechanics/expectations, budgets, model evidence, advisor/orchestrator, validation, minimal eval. Open before a sweep/model change/eval build.
