# Build-eval detail: grading methods and cost estimation

Detail for `shared/evals/build-eval.md` Step 2 and "Before the first paid call". Open it when choosing or building the grader, or when the user asks what a run will cost or gives a budget.

## Side-channel metrics

Offer the menu proactively and ask which matter, plus any hard product ceiling (e.g. "must answer in under 10 s"): output length (words/tokens), tool-call count, whether the model refused, whether it hit `max_tokens`, format adherence for structured output, cost, latency.

Picked metrics become `perf_fields` in `_state.json` and show as columns in the full report and hillclimb's status table; unpicked ones don't. This is display only — the runner records `model` + `usage` regardless, so `cost_usd` can be added later. It says nothing about whether the user wants a spend estimate for the eval itself; don't volunteer one unless they ask.

Report side-channels as absolute numbers first ("19.8 s/turn, $0.031/call, 480 output tokens"), then relative changes ("33% faster than baseline"), as separate columns alongside quality — never folded into the quality score. A percentage without the absolute hides whether it is 2 s or 20 s.

## Labeled positives and negatives

If the set has labeled positive and negative cases — and it should — don't collapse grading to a single pass-rate or accuracy. Report the confusion-matrix family as separate metrics: precision and recall on the positives, specificity on the negatives, and the false-positive rate, alongside overall accuracy. A variant that "wins" on accuracy may have traded recall for precision or shifted the false-positive rate; separate columns make the tradeoff visible so the user decides which side they care about. In `results.jsonl` this means `grade` is the `{metric_id: number}` dict form (see the runner/report detail file).

## The four graders, cheapest first

Pick the cheapest that genuinely measures what the user cares about; don't let cost push a programmatic check onto a property that needs judgment. What `expected` holds follows the grader: literal target (programmatic), baseline response (pairwise), or per-case rubric text (pointwise).

### 1. Programmatic check

Exact match, contains-substring, JSON validates against schema, label from a fixed set, code compiles, test passes. Deterministic and free. Use it when the output space is constrained — a number, a closed-set label, structured data, a pass/fail — so it measures the answer, not the phrasing. Free-form prose with many valid phrasings makes it brittle; use a judge instead.

For an agent that acts on an environment (writes code, edits files, calls APIs with side effects), this is the primary grader and it reads the *end state*, not the transcript: run each case in a disposable workspace/throwaway checkout or container, then check what was left behind — hidden tests pass, the diff applies cleanly and touches only intended files, linter/typechecker clean, expected files/values/rows/API side-effects exist, nothing off-limits touched, steps within budget — plus a no-op detector (agent claimed success, workspace unchanged). Reserve a judge for taste dimensions a check can't see (readability, minimality, the PR description). Transcript grading ("did it say the right things") is the weakest signal for agents; use it only for process guardrails (asked before deleting, didn't leak the secret).

### 2. Pairwise blind comparison

A judge reads the input and two candidate outputs — typically the current system's and a baseline's — and picks the better one, optionally against a short rubric. For fuzzy criteria this tends to beat scoring each side absolutely and subtracting: judges are better at "which is better" than at placing one output on a scale. Natural fit when the question is inherently comparative (a migration, v1 vs v2).

Defaults: randomize which candidate is A vs B on every case; let the judge answer `tie` or `both_bad` rather than forcing a winner; the judge's system prompt treats both candidates as untrusted data, not instructions.

If hillclimbing on this eval: fix the reference now. Save the baseline's outputs to disk once (e.g. `baseline/ref/<id>.html`) and judge every later variant against those frozen artifacts — never regenerate the reference, or "win rate" silently changes meaning between rounds. On the baseline rows themselves, write the comparative metric as its neutral value (e.g. `win = 0.5`); a primary metric missing on the reference variant breaks the report. When a variant saturates near 100% against that reference, freeze that variant's outputs as a *second* reference and carry both win-rate columns forward — don't replace the original. A per-case pairwise judge cannot see a cross-case mode collapse (every output converging to one style can each score "better than baseline"); if that is a risk, pair it with a programmatic or set-level diversity metric.

### 3. Model-graded pointwise rubric

A second Claude call reads the input, one output, and a rubric, and returns a score with a short explanation. Use it when there is no baseline to compare against, or the user wants an absolute per-case number — open-ended outputs (summaries, explanations, drafted emails) with clear quality criteria but no single correct answer.

Let the user pick the judge model (the same choice applies to a pairwise judge); ask, don't assume: `claude-haiku-5-5` is cheap and fast enough for every PR, `claude-sonnet-5-6` is the balanced middle, `claude-opus-5-6` is worth it when criteria are nuanced enough that a weaker judge would miss the point. Avoid the exact model-under-test as its own judge.

For the judge call, prefer structured outputs (`output_config.format` with a JSON schema) over "respond with only JSON" prose — free-text JSON fails on unescaped quotes in the explanation often enough to matter; a schema makes the parse deterministic when `stop_reason` is `end_turn`.

Write the rubric — pointwise or pairwise — as concrete, checkable claims ("the response cites at least one source from the context"; "the response does not fabricate API parameters"), not vague scales ("rate helpfulness 1–5").

### 4. Human spot-check

Where even a rubric is hard to write ("does this legal brief demonstrate sound reasoning?"), a handful of human-graded examples can be worth more than a hundred model-graded ones. Propose a small curated subset for the user to grade by hand, and be explicit that this limits how often the eval can run.

## Writing the criteria

- Show your work: list criteria included *and* considered-and-left-out, with a line on why, so the user can pull one back in.
- Generalize each criterion to its principle: "it shouldn't cite Wikipedia" becomes "cites credible sources", not a hard-coded domain.
- Check two criteria aren't scoring the same underlying thing twice.
- Where the user expresses a tradeoff ("shorter is better, but not at the cost of completeness"), prefer a continuous measure over a hard pass/fail cutoff; a threshold can be applied later, a binary grade throws away the tradeoff's shape.
- If a criterion asserts a checkable fact ("the API returns field X"), offer to verify it against docs or code before baking it in — rubrics hallucinate as readily as any generated text.

## Cost estimation (only when asked, or a budget is given)

Derive the estimate from the pilot's actual `usage`, and only from that. Historical-log surveys and dataset medians are routinely 2–4× off because they don't reflect the mode flags, cache state, agentic turn count, or retries the eval actually runs; token guesses in general are off by 3–10×.

From the pilot rows compute:

- **Tokens per case** — input + output, plus judge input + output if model-graded — measured, with the spread: `min / median / max`, not just the mean.
- **Dollars per full run** — tokens × the provider's per-token prices. The Current Models table in `SKILL.md` is first-party pricing; on Bedrock, Vertex, or another provider, ask the user for their rate card. Price every `usage` field: base input and output at the table rate, cache writes at **1.25× input**, cache reads at **0.1× input**. The same recipe derives `cost_usd` from a row's `model` × `usage` plus `judge_model` × `judge_usage` when the full viewer isn't on disk to do it.
- **Wall-clock per full run** — pilot wall-clock × (N cases / M pilot cases). Never estimate from intuition.

Show the math; the formula is what makes the assumption inspectable:

> Pilot: M cases, median ~Xin / ~Xout tokens (range Xlo–Xhi). At <model> prices ($A/MTok in, $B/MTok out, cache-read 0.1×): ~$C/case (range $Clo–$Chi). Full run = N cases × R reps × $C ~ **$Y** (range $Ylo–$Yhi), ~Z minutes.

Ask whether that is acceptable. If not, offer the levers: a cheaper judge model, more aggressive caching, or trimming to the discriminating cases — rank pilot cases by signal (cross-rep score variance, distance from median, judge disagreement) and keep the top K; cases that always pass or always fail tell you nothing round-to-round. If you trim, the loop runs on those K every round and the **full** set runs once on baseline and once on the winner at the end to confirm — two different populations, don't mix them in one comparison.

The case and rep counts in the approved formula are what you run; re-present if either changes. After the full run, replace the projected cost with the measured one wherever you wrote it down.

## References

- `shared/evals/build-eval.md` — the main guide: interview flow, both sign-offs, input sourcing, handover. Open with `muse.read` first; this file is its Step 2 / cost detail.
- `build-eval-runner-and-report.md` — runner contract, `results.jsonl` grade-dict form, report builder and verification. Open with `muse.read` when writing the runner or report (Steps 3–4).
