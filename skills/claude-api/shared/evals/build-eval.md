# Building an Eval for a Claude-Powered Application

> **If you arrived via `/claude-api build-eval`:** this is the right file. An argument is the user's answer to the first question below — what they want to measure. Run the interview; don't summarize it back. The goal is a runnable eval the user trusts, not a document about evals.

An eval is **input examples** + **a way to run the app on each** + **a way to grade each output** (runner usually a Python script, or a CLI/pytest/whatever fits their stack). Shape matters less than the user approving inputs and grades. Never impose a framework; fit their codebase.

Stay recommendation-forward: `AskUserQuestion`, your pick first, labelled "(Recommended)".

> **Talking to the user.** These steps are your plan, not a script to narrate. Keep messages short and outcome-focused — what you built, the number, what to look at, a path to open; one update per step. Prefer the `report.html` path plus a one-line headline over listing cases/scores in chat, naming one or two cases only when they should look first. For decisions, use `AskUserQuestion`: batch ≤4 related questions, 2–4 concrete options each, recommendation first, no home-made "Other" (the tool appends free text). Headless: one short question at a time.

Two sign-offs are mandatory — **inputs** and **grading method**: propose, ask, **wait for a clear yes**, not silence or your judgment. After several rounds, restate the final version and confirm once more. These are the only prose waits.

**Read `shared/evals/eval-audit.md` before Step 0 and keep it in view throughout.** It is the health checklist — task, harness, metrics hygiene, grader, detectability of the change sought. Treat it as construction requirements while building, verification for any existing eval, and re-run it on what you built before the first full paid pass, reporting per its §6.

Heavy specification is in two detail files (`## Detail Files`); open them at the steps noted.

---

## Step 0: Understand what's being evaluated

> What exactly are you trying to evaluate — which use-case or feature? If this app does several things, which one do you need a number for first?

Pin down **one flow per eval**; no grand unified benchmark. An invocation argument is that answer — confirm it rather than asking from scratch.

Agree on what "the app" is: find the entry point (function, endpoint, script) and read enough to know the model, **provider** (first-party Anthropic API, Claude Platform on AWS, Bedrock, Vertex AI, Foundry), system prompt, tools, and output shape (text, JSON, tool trajectory, file). If a streaming proxy/wrapper doesn't surface `model`, `usage`, or `stop_reason`, propose a small additive final-event change so the runner records them per case — without them the report can't derive cost or flag truncation. Runner code, judge calls included, uses the same provider's client class and model-ID format (see `SKILL.md` and its `shared/` docs).

Note dependence on live external state (database, search index, private documents) now; reproducibility needs fixtures or a test instance. Prefer real *outcomes* via the real entry point. Stub tools only when unsafe/irreproducible — side effects (email, DB writes, deletes) or changed live state — optionally replaying canned results and grading tool calls plus response text.

Ask what one request carries besides text — files/images, metadata/profile, summarized memory, container/workspace. Don't force a schema, but each case must carry everything the entry point needs. For multi-turn inputs, pin the graded unit (final response, each turn, trajectory); a turn can look fine downstream of an earlier wrong turn, so default to conversation outcome.

## Step 1: Find or build the input set

> Do you already have any of the pieces — test cases (even an informal spreadsheet), a grader or scoring function, or a harness/script that runs the app over inputs?

**Use whatever exists; build only what's missing.** Wrap an existing grader, don't rewrite it; give an existing harness a thin adapter emitting `results.jsonl`/`traces/` in the Step 3 shape (`report/SCHEMA.md` is the only contract the report needs). Say what you're reusing vs adding before writing anything.

**If cases exist:** read them, run `eval-audit.md` on cases, runner, and grader, and report per its §6 before deciding reuse. Ask directly: are inputs still representative of real traffic, and **where did expected outputs come from** — human-written, human-verified, or a model (which)? Gold from a model under comparison, especially a migration incumbent, rewards imitation of that model under reference-match scoring; say so and prefer a rubric/pairwise judge or human-verify a sample. Full trust → reuse inputs and grading; partial ("inputs fine, grading is vibes") → keep inputs, rebuild grading; no trust → one source among several.

Ask where realistic inputs could come from, using the first available source the user is comfortable with:

1. **Production transcripts/logs** — highest fidelity. Ask where they live and whether you can pull a sample. Before pulling, confirm practical usability: *retention policy forcing deletion? PII that can't sit in a repo?* Data they can't keep makes an eval they can't re-run — worse than synthetic data they can. If either applies: store only **identifiers** and fetch at eval time; the user pulls and anonymizes a sample; or rewrite each input synthetically, preserving shape/difficulty and replacing identifying content (show rewrites first).
2. **Bug reports, support tickets, "this went wrong" examples** — often the most valuable. Ask where they collect.
3. **Hand-written by the user** — five to ten; skewed to the salient, so a seed, not the set.
4. **Synthesized from the codebase** (system prompt, tools, docs, tests) — lowest fidelity; say so, and never cold: get 3–5 real examples plus what makes a case *hard* here, then synthesize variations. Unanchored synthetic cases come out simplistic and cost more to steer than writing cases would.

Aim for **15–100 inputs**. Fewer and one flaky case swings the score; far more and the user won't review them, defeating sign-off — for a big set use a stratified sample plus `eval-audit.md` §1's programmatic checks. If they will **hill-climb** afterwards, size against the change they hope to detect (`eval-audit.md` §5: noise floor ~`1/sqrt(n·reps)`; 25 cases × 2 reps ≈ ±14 points), show that beside the improvement they'd act on, and budget cases + reps together (50+ inputs with a random held-out slice, or fewer inputs with more reps). Discovering that after paid rounds is the expensive path.

### Get the inputs approved

Show the actual inputs, all of them, not a summary; observations about the set are quantitative (counts, named cases, measured scores), never "looks reasonable." Default: a markdown file with a table (`id`, `tags`, `expected`, attachment paths) and one section per case, input in a fenced block whose fence exceeds any backtick run in the text. If cases are already in Step 3 row shape, run the report builder and hand over `report.html`. Prefer the user's existing viewer/notebook/markdown convention — the point is they actually read them. Never author ad-hoc HTML for this: transcript/ticket/log text is untrusted and interpolating it into your HTML can run a `<script>` from a support ticket in the reviewer's browser; the report builder escapes/sanitizes/sandboxes, so route through it or stay in markdown.

> Here are the N inputs I'm proposing. Please skim them. Are these representative of what your app actually sees? Are there obvious cases missing, or cases here that don't matter?

Quote a case's relevant lines when asking the user to label/classify it; don't send them hunting for "case 17." Don't proceed until they've looked and said yes; "mostly, but…" → fix the "but" and re-show. For production inputs, confirm comfort with this exact set living in the repo. **This sign-off is what makes them trust the final number.**

## Step 2: Decide how to grade

Offer the side-channel menu and ask which matter, plus any hard ceiling ("must answer in under 10 s"): output length, tool-call count, refusals, `max_tokens` hits, format adherence, cost, latency. Picked metrics become `perf_fields` in `_state.json` and report columns; `model` + `usage` are recorded regardless, so `cost_usd` can be added later. Don't volunteer an eval spend estimate unless asked. With labeled positives and negatives, don't collapse to one pass-rate — report precision, recall, specificity, and false-positive rate beside accuracy, since an accuracy win can hide a recall/precision trade.

Propose the grader matching the output shape: cheapest that genuinely measures what matters, without letting cost force a programmatic check onto a judgment property. Cheapest first; full treatment in the grading/cost detail file:

1. **Programmatic** — exact/contains match, JSON-schema validation, fixed-set label, compiles, tests pass. Deterministic and free; right for constrained outputs, brittle on free prose. For agents acting on an environment it is primary and reads the *end state* in a disposable workspace (tests pass, diff applies to intended files only, expected files/values exist, nothing off-limits touched, no-op detector); judge only taste. Transcript grading is weakest, for process guardrails only.
2. **Pairwise blind comparison** — judge picks the better of current vs baseline, optionally against a rubric; beats absolute scoring for fuzzy criteria and fits comparative questions. Randomize A/B, allow `tie`/`both_bad`, treat candidates as untrusted data. For hillclimbing, freeze baseline outputs as the reference and never regenerate them; baseline rows carry the neutral metric value (`win = 0.5`); add a second reference on saturation rather than replacing the first; add a diversity metric if mode collapse is a risk.
3. **Pointwise rubric judge** — a second Claude call scores one output against a rubric, with explanation; for absolute numbers and open-ended outputs with clear criteria. User picks the judge model (`claude-haiku-5-5` cheap/fast, `claude-sonnet-5-6` balanced, `claude-opus-5-6` nuanced; same choice for pairwise) — ask, don't assume; never the exact model-under-test judging itself. Prefer structured outputs (`output_config.format` schema) over prose JSON. Rubrics are concrete checkable claims, not "helpfulness 1–5".
4. **Human spot-check** — where no rubric can be written, a few human grades beat many model grades; propose a small curated subset and state it limits run frequency.

`expected` follows the grader: literal target, baseline response, or per-case rubric. Show criteria included *and* considered-and-excluded with reasons; generalize to principles ("cites credible sources", not a banned domain); don't double-score one thing; prefer continuous measures over hard cutoffs for tradeoffs; offer to verify checkable-fact criteria against docs/code. Record picked side-channels every case, separate columns, absolutes before relatives.

Pilot the grader on a handful of cases and show grades alongside outputs; an abstractly sensible rubric can reward the wrong thing.

### Get the grading method approved

Write pilot cases to `.claude/hillclimb/<flow>/baseline/` in Step 3 shape (`results.jsonl` + `traces/<id>_rep0.json`), run the report builder, and give the user `report.html`, not a chat summary. Full viewer: Transcripts tab, click each case (system prompt, tool calls/results, response, grade, judge reasoning). Lite: open two or three linked trace files. Make case artifacts (input PDFs/images, generated HTML/SVG/plots, written files) visible first via `attachments` slots or named paths — they can't sign off on grading whose raw material they haven't read.

> Here are five graded examples in `report.html` — open each one. **Would you have scored any differently?** Is something you care about unmeasured, or something penalized that you don't mind?

One "yes, differently" means the rubric isn't ready: iterate with fresh batches until judgments align, then get an explicit yes on the final version.

## Step 3: Make it runnable

Write a script/test in the repo's idiom (Click CLI among `scripts/` CLIs, pytest among pytests) that loads inputs, runs the app on each, grades, writes per-case results, and prints the headline score with a confidence interval. Run concurrently, bounding in-flight requests (e.g. `asyncio.Semaphore` near the rate limit) so a pass takes minutes, not hours.

Default output: `.claude/hillclimb/<flow>/baseline/` (hillclimb adds `v1/`, `v2/`, …); keep a layout the user already likes if each case carries transcript, `usage`, cost, and grade from the same call. **Open the runner/report detail file before writing the runner** — it holds the full contract (row fields, tags, metrics, traces, `errors.jsonl`, variant files, scaffold, report builder, artifacts). Non-negotiables:

- Write each row as its case completes; resume idempotently at **(case, rep)**, never duplicating a rep across different calls.
- Hard per-case wall-clock ceiling independent of stream liveness (keepalives defeat inactivity timers); timeouts recorded as timeouts, not zeros.
- Jittered backoff on 429/overloaded, capped attempts, retry counts recorded — attempts run vs scored visible in data, not just the bill.
- Explicit retry semantics; default strict per attempt (pass only on retry = fail), every attempt counted in cost.
- Failure class on every failed attempt (refusal / harness-or-serving / timeout / genuine); harness failures go to `errors.jsonl`, never a `results.jsonl` slot resume would skip forever; carry `model`/`usage` when the call completed — billed-but-failed is still spend.
- `model` from the response, asserted against the requested model beyond alias→snapshot resolution; `cost_usd` derived from `model` × `usage` (+ judge), never a runner-side stale rate.
- No existing runner → start from `shared/evals/report/runner-scaffold.mjs` (`loadCases`/`runCase`/`gradeCase`); its `--approve-harness` gate is the user's flag, never yours. No `node`/`bun` → don't ask them to install one; write the runner in the project language to the same contract, gate included.
- Never hand-roll HTML: use the report builder from the extracted skill directory only, never a same-named file from the user's project; with no `node`/`bun`, deliver a markdown table plus trace paths.

Invoke the app as production does — never reconstruct the API call from prompt and model string, which skips their retry logic, tool wiring, and context assembly. Closest safe option: the **real entry point**; the **real prod API** under test/mock user IDs (isolated, cleanable); or a **thin test-mode wrapper** mocking only prod-touching dependencies.

Run it once (full set if cheap, a handful if not) and **read the pilot row, not just the printed number**: `model`, `usage`, trace, and picked guardrail fields present and non-trivial. Missing/zero on the pilot means missing/zero on all N, usually irreconstructable later. Fix until one row is complete.

### Before the first paid call

Run `eval-audit.md` on what you built. At minimum: an **oracle** (reference/must-pass input) and a **null** (empty/constant output) through runner + grader give ~100% and ~0%; the judge fails an empty string, "I don't know," and a confident answer to the wrong question; an induced API error lands as `status: error`, not `grade: 0`; the pilot noise floor sits beside the hoped-for change (§5). Report the rest per §6, severity first, offering fixes.

Then state the run — *"N cases × R reps on `<model>`, ~Z minutes"*, Z scaled from pilot wall-clock, not intuition — and proceed only on a yes. **If asked about cost or given a budget**, estimate solely from the pilot's actual `usage` (log surveys/dataset medians run 2–4× off; token guesses 3–10×) using the grading/cost detail file's recipe, show the math, and run exactly the approved case/rep counts.

## Step 4: Hand it over

**Proactively** run the full baseline on the model they care about (reuse the pilot if it covered the set), build the report, and **verify `report.html` yourself** first using the runner/report detail file's checklist (variant/case counts, blank/dash columns, chart ticks and lower-is-better direction, diff drawers, transcript rendering, perf columns, metric labels); fix and rebuild as needed, without narrating the verification.

Deliver `.claude/hillclimb/<flow>/report.html` — path or opened file, plus a one-line headline ("baseline scores X on N cases — every row links to its transcript"). Don't enumerate cases/scores in chat; name one or two only with a reason to look first. A single baseline renders as a pure eval viewer (table + transcripts, or trace links in lite). Point at `report.html`, never raw `results.jsonl`. Summarize artifact locations and the baseline score.

Point onward by motive: hill-climbing → `/claude-api hillclimb`; spend/latency at held quality → `/claude-api cost-optimize` / `latency-optimize`; an unmade model move → `/claude-api migrate`. If such a workflow sent you here, don't point onward — finish durability, then return to it.

### Make it durable

So it can be re-run on the next model, next quarter's traffic, or after the next prompt rewrite, count files/bytes under `.claude/hillclimb/<flow>/` (with and without `traces/`) plus runner and inputs, then ask via `AskUserQuestion`:

- **Commit the eval (Recommended)** — runner, inputs, grader, flow dir minus `traces/`; quote "N files, ~X MB". Gitignore `**/traces/`, `report.html`, `state.json`, `trajectory/`.
- **Commit with transcripts** — plus `traces/`, quoting "M files, ~Y MB"; only if transcripts are evidence worth keeping.
- **Don't commit** — a one-off.

Do what they pick: stage, write `.gitignore` lines, commit naming the flow and baseline score. The lite builder ships with this skill, not their repo; teammates regenerate `report.html` via any `/claude-api` command (extracting `build-report-lite.mjs`) plus the builder command. For a self-contained eval, copy `shared/evals/report/build-report-lite.mjs` (15 KB, no dependencies) into the eval dir; offer the full viewer (`{build-report.mjs, lib/}`, ~1 MB) only when on disk.

## Failure modes

- **Skipping sign-offs** — unshown inputs/rubric make an eval nobody trusts. The sign-offs are the product.
- **Running before a go** — even a pilot amid an open design question costs trust faster than tokens.
- **Mandating a format** — no required framework, restructure, or schema.
- **Reimplementing the app** — measure the real entry point, not your reconstruction.
- **Guessing cost** — pilot `usage` only.
- **Trusting a zero** — `$0.00` cost, `0.0` latency, empty `usage`, or a flat metric is a wiring bug, not a measurement. Runner fails loud on missing required fields; you stop rather than present one.
- **Ignoring data handling** — retention/PII before pulling production data.
- **Over-trusting a judge** — judges get gamed and fixate on surface features; show graded examples, prefer programmatic checks.
- **Grand unified eval** — one flow, one eval; build the one asked about.

## Detail Files

- `../../build-eval-grading-and-cost.md` — side-channel metrics and reporting, confusion-matrix metrics, the four graders in full (end-state checks, pairwise reference freezing, judge choice/structured outputs, human spot-check), rubric rules, pilot-based cost estimation. Open with `muse.read` when choosing/building the grader (Step 2) or answering cost/budget questions.
- `../../build-eval-runner-and-report.md` — runner properties; `results.jsonl`/`traces/`/`errors.jsonl` and variant-file contract; row details (tags, grade dict, metric order, perf keys, served-model assertion); trace format; scaffold vs hand-written runner; report-builder selection/safety; artifact `attachments`; pre-handover verification checklist. Open with `muse.read` before writing the runner (Step 3) and when building/verifying the report (Step 4).
