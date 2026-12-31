# Hill-climb prerequisites and planning detail

Detail for `shared/evals/eval-hillclimb.md` Steps 0–2. Open it at the start of a hillclimb, before confirming the eval, proving it can be climbed, agreeing the goal and scope, or presenting a budget and plan for approval.

## Step 0: a runnable eval, measuring the right thing

Ask whether the user has an eval script runnable from the command line against a fixed set of prompts that prints a score. If yes, get the command and where it writes per-case results. Ask whether the runner retries failed cases and, if so, which attempt's grade, transcript, and usage land in the results: score strict per attempt — a case that passed only on retry is a fail unless the user decides otherwise — and make sure retry attempts show up in cost accounting rather than being silently absorbed.

Make sure the eval measures the outcome being improved, not a behavior assumed to correlate with it. If a behavioral proxy is used because the real outcome is too expensive to measure every round, say so up front and run the winner on the real eval once at the end.

Each run must capture, per case, the full transcript, `model`, `usage` (input/output/cache token counts), and the grade dict — not just an aggregate score. The transcript and score for a case must come from the same model call; do not re-run the model separately to collect a transcript and then grade a different sample. Search the codebase for an existing runner or wrapper that already persists those fields before building anything new. Run the eval once to confirm it works and see the output shape, or work from a recent results file if one is handy.

Then read `shared/evals/eval-audit.md` and run it against the eval — cases, runner, grader — reporting per its §6. An eval that was not built by `build-eval` has not had these checks; Step 0.5 below is the must-pass subset, not the whole list.

With no eval, stop: hill-climbing without one is editing and hoping. Route the user to `/claude-api build-eval`, read `shared/evals/build-eval.md` and run that flow, and come back when there is a script and a baseline number. If the reason for hill-climbing is a model migration, read `shared/model-migration.md` alongside the main guide so proposed changes account for the new model's breaking changes and behavioral shifts.

## Step 0.5: prove the eval can be climbed

A runnable eval is not yet a trustworthy one. Before spending a round, rule out the harness lying: a hill-climb on a broken measurement is worse than none, because you will "improve" an artifact, declare victory, and ship nothing. `shared/evals/eval-audit.md` is the full checklist; these checks must pass before round 1, each having silently wrecked a run:

- **Prove the eval can detect the win you're after.** From the baseline at its actual rep count, put three numbers in front of the user: the noise floor on the Step 1 target (paired-difference CI half-width at the current n × R; `shared/evals/eval-audit.md` §5 has the arithmetic), the headroom (ceiling minus baseline), and the smallest improvement they would act on. If the noise floor is bigger than either, the loop cannot show a real in-scope win no matter how good the changes are — say so now, not after five rounds, and offer more reps, more cases, or a finer-grained metric before starting.
- **Prove the mechanism is actually wired.** Whatever the score depends on — a memory store the agent writes to, a tool it should call, a file it should read — run a one-off probe that it takes effect end-to-end before trusting any score: write a value and read it back through the same path the eval uses, or confirm the tool actually shows up in the agent's tool list. If the eval comes back as though the mechanism does nothing, check the wiring before concluding "the model can't do this."
- **Recompute the headline number from raw per-case results.** Do not trust an aggregate field in a manifest; recompute the number you will report from the per-instance values in `results.jsonl`. Mean-vs-sum and similar aggregation mixups produce spectacular phantom results that look exactly like a breakthrough until hand-checked. A too-good-to-be-true number is a measurement bug until a manual cross-check says otherwise; make the cross-check a step, not a lucky catch.
- **Spot-check the grading on the baseline failures.** For a handful of the lowest-scoring baseline cases, read the model's actual output, the judge's reasoning, and the expected value: did the judge grade fairly, and is the ground truth correct? A wrong rubric or expected value sends every round chasing a harness fix for a measurement error. If you find one, fix the rubric/GT and re-grade the baseline in place — re-run the judge on stored transcripts, no model re-run needed — before round 1. While there, triage every zero-scoring baseline case as harness error vs grader verdict (read the per-case error field or errors sidecar, wherever the runner records failures) and exclude harness-error cases from the scored denominator before round 1. Spot-check the graders your gates depend on: confirm each reads the artifact the agent actually writes and nothing outside the fixture can flip it (host repo state, pre-seeded files, wall clock). A grader that escapes its fixture measures the environment, not the agent.
- **Verify what served the requests and how the runner retries.** Run one smoke case and read `model` from the response, not your config — silent server-side substitution invalidates every comparison — and confirm request retries back off with jitter and are counted, not absorbed. `shared/evals/report/runner-scaffold.mjs` asserts both by default; a user-supplied runner needs the check (`shared/evals/eval-audit.md` §2–3).
- **If the artifact you score is generated from the artifact you tune, measure its build variance first.** Some flows put a stochastic generation step between the lever and the score: the prompt being iterated on builds something — a memory store, a retrieval index, a synthesized corpus — and the eval scores reads against the built thing. When that build runs once per variant and every rep reads the same build, reps and their CIs measure only the noise of scoring a fixed build; the build's own run-to-run variance is sampled once per variant, invisible to every gate, and can be the larger term. Before round 1, rebuild the baseline artifact two or three times with the prompt unchanged and score each build the same way: the spread across those no-change rebuilds is the floor a one-edit effect has to clear. In one climb, three builds of the same prompt spanned ~7 points against rescore noise near ±1.4 on the train mean — every edit had been compared against a single baseline build, and the loop could not tell any of them from the default. If the build spread exceeds a plausible one-edit effect, build K times per variant and compare build-pooled means, or move the lever closer to the score; adding reps over one build cannot see it.

If the flow spawns subagents, also confirm the parameters being iterated on — model, effort, prompt — actually reach every subagent and that traces capture their turns; a knob that silently does not propagate makes every round on it a no-op.

If there is a choice of which eval or slice to climb on, pick the one with the most signal per token:

- **The mechanism must actually drive the score** — disable it and re-run; if the score barely drops, the eval is not measuring what you are tuning, and no amount of tuning will show up.
- **Low run-to-run variance at small rep counts** — if the baseline's per-rep scores swing widely, a "win" is indistinguishable from variance. Raise reps or pick a calmer slice rather than chasing noise.
- **An inspectable mechanism** — prefer an eval where you can see why a variant won (an artifact it wrote and reused, a tool-call trace) over a black-box delta you cannot attribute and that may not generalize.

## Step 1: goal, scope, and wiring

"Make the number go up" is only one thing a hillclimb is for, and the loop behaves differently for each, so always ask the goal before anything else, via `AskUserQuestion`, listing the metrics and perf fields the eval actually records:

> What should this hillclimb optimize?
> - **Raise `<headline metric>`** (Recommended when the eval is new and the score has obvious room)
> - **Cut cost per request** — hold `<headline metric>` within noise of baseline
> - **Cut latency** — hold `<headline metric>` within noise of baseline
> - **Move to `<other model>`** and recover `<headline metric>` on it

The answer sets three things: the primary target the analyzer is pointed at each round (Step 4), the metric the stopping condition is phrased against (Step 2), and the guardrails — every other recorded metric becomes a must-not-regress-outside-noise constraint rather than something to improve. If the goal is cost or latency, make sure `cost_usd` / `latency_s` is in `_state.json`'s `perf_fields` whether or not it was picked as a display column in build-eval; the goal forces the column. Record the goal in `_state.json` (e.g. `"approve_each_round": false, "goal": {"target": "cost_usd", "direction": "lower", "hold": ["accuracy"]}`) so a resumed session does not silently revert to climbing the score.

Then ask which part of the app is on the table:

> What do you want me to iterate on? For example:
> - The system prompt
> - A specific skill or instruction file the agent reads
> - Tool descriptions
> - Model choice or API parameters (`effort`, `thinking`, `max_tokens`)
> - The agent loop / harness code itself
> - All of the above — whatever moves the target
>
> And is there anything that's off-limits — parts of the prompt or code I should leave alone even if I think changing them would help?

Record the answer; it defines what you edit each round, and the off-limits list is a hard constraint — a change that improves the score but violates it is not an improvement. Also have the user name the harness paths — the runner script, grader, and any file the eval command executes — and record them in `_state.json.harness_paths` (repo-relative). The runner refuses to start when any of them changed since the user last ran it with `--approve-harness`, so an unreviewed edit to a listed file surfaces as a stopped round rather than a silently different eval; the gate detects changes to the files it digests, while the session allowlist for the runner command is the boundary itself (see `eval-hillclimb-loop-and-handover.md`). If the user says "whatever moves it," that is fine, but still ask about off-limits, because there is almost always something (a compliance disclaimer, a tone requirement, a tool that is contractually required). For a cost or latency goal, model choice and API parameters (`effort`, `max_tokens`, caching) are usually the biggest levers — make sure they are explicitly in or out.

If the target is a skill or instruction file, confirm how it reaches the model during the eval: appended directly into the system prompt, which isolates "is the content good?", or loaded through the app's real skill-discovery path, which also tests "does the model find and use it?" Both are valid and they measure different things; ask which one the user wants and make sure the eval runner matches.

Two things you can choose freely unless the user objects: the model that reads transcripts and proposes changes does not have to be the model under test — using a stronger model for diagnosis is often worth it — and the proposed changes do not have to be prose. If a concrete helper script, a code snippet, or a worked example would guide the model better than another paragraph of instructions, write that instead.

## Step 2: stopping condition, budget, and plan approval

Ask via `AskUserQuestion` how many rounds to run before checking back in:

> One pass over the full set is N cases × R reps on `<model>`, roughly ~Y minutes. How many rounds before I check back in?
> - **Until plateau (Recommended):** keep going until the Step 1 target improves by less than delta for K consecutive rounds (K >= 3 — two flat rounds is too few to call a plateau), or a guardrail metric regresses outside noise, then report.
> - **One round at a time:** propose, run, report, ask again. Pick this to steer each change.
> - **N rounds:** run N, report, ask whether to continue. (User types N.)

This is both the stopping condition and the check-in cadence; the loop runs autonomously between check-ins. Set delta above the noise floor from Step 0.5 — a stopping threshold finer than the eval can resolve never fires honestly.

**If reducing cost is itself the Step 1 goal** — not just a ceiling on this loop — read `shared/evals/cost-hillclimb.md` before planning rounds. It narrows this guide's loop to the cost objective, with a lever search order (caching health -> prompt audit -> a model × effort staircase walk -> prompt climb on the frozen model -> a down-left re-probe -> a registered joint confirm), pre-registered adoption gates, and cost-specific stopping rules. (`shared/cost-optimization.md` is the no-eval checklist for the same goal; inside this loop, follow `shared/evals/cost-hillclimb.md`.)

**If cutting latency is the Step 1 goal**, read `shared/latency-optimization.md` before planning rounds, then `shared/latency-optimization/search.md`: it measures model, effort and thinking together and then tries the other changes in combination on the best of those, which one change per round cannot do. Use this loop for its saved state, and to climb prompt-text changes once that search has fixed the model and effort. That guide's rules win here: the quality bar the user set there rather than this loop's "within noise of baseline" (the two coincide only when the user gave no bar), its tasks set aside and final re-run, a fixed concurrency for timed runs rather than a maxed-out one, and the noise rules (`shared/latency-optimization/measuring.md`) this loop's deltas must clear (interleaved configurations, three full passes for the configuration you keep and for the baseline it is compared with, a fixed measuring client and path, and "can't tell" reported as such). In each row's `latency_s`, record that task's value on the wait that guide settled on (for time to finish, the whole task's seconds; for a first-token metric, the first call's). Compare configurations at the chosen percentile, computed yourself from `results.jsonl`, because the report's latency column is a mean. The runner scaffold's `latency_s` leaves out retry waits and failed attempts, so record those separately when retries may be part of the slow tail.

**If the user asks what the loop will cost or gives you a budget**, also present the total loop cost — baseline plus every planned round — and get a ceiling. Estimate it from real numbers, do not guess:

1. From a recent results file (or a small sample run if none exists), sum the `usage` fields across all cases, including judge calls if model-graded.
2. Multiply by the per-token prices for the user's provider — the Current Models table in `SKILL.md` is first-party; ask or look up if they are on Bedrock/Vertex/etc. Cached reads are ~10× cheaper than base input. This gives the cost of one pass at one rep.
3. Measure wall-clock for that pass — time a real run end-to-end and scale; do not estimate.
4. Add a rough allowance for the per-round analysis turns, typically small relative to the eval itself.

Present `(N + 1) × R × $X` and ask what total spend they are comfortable with. If they hesitate, offer the levers: fewer rounds, fewer reps, a cheaper judge model, or trim to the discriminating cases (rank by cross-rep variance from the baseline run, keep the top K, then run the full set on baseline + winner at the end to confirm). Whatever they pick, the default inside the loop is still to run the same set every round; never silently subset it to fit. The N, R, and case count you present must be what you actually run — if reps/split later push the total above the approved ceiling, mention it before proceeding.

When the goal is cost and the candidate change is prompt text, price the instruction itself first — its per-request input tokens × requests per case, against the predicted saving; some candidates disqualify on paper before you spend a round.

### Get the plan approved

Before you touch any files, confirm the plan with the user and get a clear yes. Three pieces:

- **A scope table** — two columns, "will change" and "won't touch," populated from Step 1. The user should be able to glance at it and know exactly which files and knobs are in play.
- **Who applies changes** — by default you apply each round's change and the user reviews the result; offer the alternative of showing each round's diff for a yes/no before it runs (recommend it when the artifact is customer-facing copy, legal/medical/regulated content, or anything the user said a human must own). Record the choice as `_state.json.approve_each_round`.
- **A short approach paragraph** — how you intend to run the loop. For example: *"Each round I'll have a fresh analyzer read the train traces and propose one change; I'll apply it, rerun the full set, and post a status table. I'll spend rounds only on changes big enough to show above the eval's noise floor — a rewritten section or a new rule, not a reworded line. Early on I'll try different levers (tool descriptions, the system prompt, `effort`) to find where the headroom is. Running 8 rounds max."*

Do not make the user ask for this; produce it by default. It is what lets them trust the loop enough to let it run without checking in every twenty minutes.
