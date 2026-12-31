# Build-eval detail: runner contract, report builder, artifacts, verification

Detail for `shared/evals/build-eval.md` Step 3 and Step 4. Open it when writing or adapting the runner, choosing/running the report builder, wiring artifacts into the report, or verifying `report.html` before handover. The field reference is `shared/evals/report/SCHEMA.md`; the full `_state.json` shape is in `shared/evals/eval-hillclimb.md`.

## Runner properties

Write each result row as its case completes, not in one batch at the end — a crash mid-run shouldn't cost finished cases — and make resume idempotent at the **(case, rep)** key, so restarting skips exactly what's written and never produces a duplicate-rep row whose score and transcript came from different calls. Four more properties, cheap up front and expensive to discover missing mid-run:

- **Hard per-case wall-clock ceiling, independent of stream liveness.** A hung streaming connection can emit keepalives indefinitely, defeating any inactivity timer; only a ceiling on total case time reclaims the slot. Fail the case as a timeout, not a zero. The timed-out call may keep running in the background — the ceiling reclaims the slot and stops further retries; it can't abort the underlying request.
- **Jittered backoff on 429/overloaded, retries visible.** A zero-delay retry loop multiplies cost invisibly and can turn one transient 429 into a torn-down batch. Back off with jitter, cap attempts, record the retry count with the attempt — attempts run vs attempts scored should be visible in the data, not just the bill.
- **Explicit case-retry semantics.** Decide which attempt's grade, transcript, and usage land in the results. Default: strict per attempt — a case that passed only on retry is a fail unless the user decides otherwise — and count every attempt in cost.
- **A failure class on every failed attempt** — refusal / harness-or-serving error / timeout / genuine failure — recorded with the attempt (in `grade` or the row's `meta` for graded outcomes like refusals; an errors sidecar for harness failures). Harness failures must not occupy the `(case, rep)` slot in `results.jsonl`, or resume will never re-run them. Carry the attempt's `model` and `usage` on the error row when the call completed, and count that usage in spend accounting — billed-but-failed spend is still spend. Zeros with different causes need different handling and are indistinguishable in the score column.

## Files per run

Output goes in `.claude/hillclimb/<flow>/baseline/` (hillclimb adds `v1/`, `v2/`, … siblings). If the user already has a results layout they like, keep it — what matters is each case carrying the full transcript, `usage`, cost, and grade from the same model call. Variant directories must be named exactly `baseline` or `v<N>`; the report builder silently ignores `v1-better-prompt`, `variant_a`, etc., so descriptive names go in `change.md`'s first line.

- **`results.jsonl`** — one JSON object per case: `prompt_id`, `prompt` (full text), ordered `tags`, `stop_reason`, `status` (`ok`, or `truncated` when the response hit `max_tokens` — the report counts truncated rows and excludes them from means rather than scoring a clipped answer as wrong), `grade`, and the picked side-channel metrics. Details below.
- **`traces/<id>_rep<k>.json`** — the full conversation, format below.
- **`errors.jsonl`** — sidecar for attempts that failed before a scorable output (API error after retries, tool exception, wall-clock ceiling, grader crash, served-model mismatch): one line per failed attempt with failure class, retry count, and `model`/`usage` if the call completed. Never in `results.jsonl`: a row at the `(case, rep)` key makes resume skip it forever and scores plumbing as a model failure. The sidecar is append-only across resumes — a `(case, rep)` appears once per failed attempt, and a later success in `results.jsonl` supersedes its error rows. The report shows the error count per variant next to the case count.

The full per-variant contract the report builder reads:

| file | scope | purpose | if missing |
|---|---|---|---|
| `results.jsonl` | every variant | per-case scores, perf, tags | no data |
| `traces/<id>_rep<k>.json` | every variant | per-case transcript | no click-through; can't audit behaviour |
| `change.md` | non-baseline | what changed and why; first non-heading line is the variant's one-line description | Harness Changes panel has no rationale |
| `change.patch` | non-baseline | unified diff of edited harness files, cut against the user's real source paths | no diff view in Harness Changes |
| `<name>.before.<ext>` + `<name>.<ext>` | non-baseline | before/after snapshot pair per edited file, in the variant dir | no cumulative vs-baseline diff |
| `summary.json` | optional | `{"description", "label", "target": "system_prompt"\|"skill"\|"tools"\|"code", "suspicious"}` | falls back to first line of `change.md` |

For a baseline-only eval, `results.jsonl` + `traces/` is the whole job. The non-baseline rows matter the moment a `v1/` is added; missing them doesn't error, it leaves the Harness Changes panel quietly empty.

## `results.jsonl` row details

- `tags[0]` is the primary grouping key (topic, task type, difficulty bucket — whichever cut the user cares about most) and becomes the section header in the eval table. Further `tags` entries render as chips next to the prompt in both eval and transcript views: put there any short label needed at a glance to make sense of a score — difficulty, source, user segment, language. Decide deliberately: if it matters for reading the result it's a tag; sidecar data (provenance IDs, raw annotator notes) goes in `meta`, which is carried through but never rendered.
- `grade` is a bool, a number, or a `{metric_id: number}` dict, with an optional `explanation: {metric_id: str}` sibling for judge rubrics. With more than one quality metric (precision/recall/specificity, say), `grade` **must** be the dict form keyed by metric id, e.g. `{"precision": 1.0, "recall": 1.0, "specificity": 0.0}` — the adapter reads per-case scores from `grade` and nowhere else, so a bare bool/number alongside multiple declared metrics renders as dashes in every metric column.
- Declare metric ids and labels in `.claude/hillclimb/<flow>/_state.json` under `metrics`, and populate every id on every case's `grade`. **Order matters:** the headline metric (Summary tab, lite report, trajectory file, `--verify`) is the first `kind: "binary"` entry, else the first entry — list the metric you care about first, not a constant format-check. Keep each `label` ≤14 characters (the full viewer's legend truncates with an ellipsis); qualifiers, units, and definitions go in `metrics.md`.
- Perf keys are read by exact name — `latency_s`, `tool_calls`, `web_searches`, `usage: {input_tokens, output_tokens, cache_read_input_tokens, cache_creation_input_tokens}` — and are the full viewer's default perf columns. If the runner didn't track some, or this flow's meaningful fields differ, declare `perf_fields` in `_state.json` so the table shows what was measured instead of zeros.
- Record `model` on each row from the response, not your config. `cost_usd` is **derived** from row `model` × `usage` plus, when present, `judge_model` × `judge_usage` (otherwise up to half the real cost is invisible) — by the full viewer when on disk, otherwise by you when reporting, using the recipe in the grading/cost detail file. The runner doesn't compute cost, so a model swap can't carry a stale rate and a swap that didn't take is visible.
- **Assert the served model:** fail the attempt loudly when a response's `model` differs from the requested one beyond documented alias→snapshot resolution — a silently substituted model (provider fallback, capacity reroute) invalidates the comparison. Silent fallback may not appear in response fields at all, so where the provider exposes usage or billing records, cross-check the aggregate against them. For models not in the full viewer's built-in price table, add `prices: {model_id: {in, out}}` to `_state.json`.

## Trace format

`traces/<id>_rep<k>.json` is a JSON list of `{role, content, thinking?, name?, attachments?}` turns, `role` one of `system | user | assistant | tool_call | tool_result`. Each tool call is its own `{role: "tool_call", name, content}` entry (content = args, pretty-printed), each tool result its own `{role: "tool_result", content}`, and extended thinking goes in the optional `thinking` field on the assistant or tool_call turn it preceded.

```json
[
  {"role": "system", "content": "You are a helpful trading assistant."},
  {"role": "user", "content": "What's AAPL trading at?"},
  {"role": "tool_call", "name": "get_quote",
   "content": "{\n  \"symbol\": \"AAPL\"\n}",
   "thinking": "Need the current price."},
  {"role": "tool_result", "content": "{\"price\": 187.42}"},
  {"role": "assistant", "content": "AAPL is trading at $187.42."}
]
```

## Scaffold vs writing your own runner

With no existing runner to adapt, start from `shared/evals/report/runner-scaffold.mjs`: copy it into the user's repo and fill in `loadCases` / `runCase` / `gradeCase`. Its CLI (`--variant` / `--model` / `--reps` / `--timeout-s`), rep-aware filenames + resume, frozen-pairwise-reference handling, read-only `_state.json`, jittered backoff, per-case wall-clock ceiling, served-model assertion, harness-integrity gate, and failure sidecar are already hillclimb-shaped, so adding `v2` later is one flag, not a refactor. Run it with `node` or `bun`, whichever is on PATH.

The gate means the first run exits 2 until the user runs it once with `--approve-harness`, recording a sha of the runner, any lockfile beside it or in the directory it is run from, plus `_state.json.harness_paths`. That flag is the user's to pass, not yours. Treat it as a change detector for the files it digests — it does not cover `node_modules/` or anything not in `harness_paths` — and when the hillclimb loop later allowlists the runner command for unattended rounds, that allowlist entry is the security boundary, not the sha.

If there *is* an existing runner, keep it, but check it has those same properties before the loop starts.

If neither `node` nor `bun` is installed (common in Python-only projects), don't ask the user to install one: write the runner in the project's language against the contract above and `shared/evals/report/SCHEMA.md`, keeping the scaffold's properties — `--variant` / `--model` / `--reps` flags, rep-aware filenames with resume, backoff, per-case wall-clock ceiling, failure sidecar, and the harness-integrity gate (a sha over the runner file plus `_state.json.harness_paths`, refusing to run on mismatch until the user re-approves — that approval is theirs to give, never yours, exactly as with `--approve-harness`).

## Report builder

Do **not** hand-roll an HTML index. Two builders in `shared/evals/report/` read the same flow directory and write the same `trajectory/scores.tsv`:

- `build-report.mjs` — the full viewer: sortable per-case table with every metric and side-channel column, click-through transcripts with rendered tool calls and attachments, per-round diffs and trend charts. It is not extracted with this skill (nor is its `lib/`), so it is usually absent.
- `build-report-lite.mjs` — always extracted with this skill: a single static `report.html` with the per-variant summary, a sortable per-case table (primary metric per variant, split, tags, prompt), and a link to each trace file. No inlined transcripts, no charts.

Pick the full builder if `shared/evals/report/build-report.mjs` exists next to the lite one **in the extracted skill directory** (the "Base directory for this skill" shown when the skill loaded), else the lite one; run with `node` or `bun`, whichever is on PATH. Only look there: never search the user's project for a `build-report.mjs`, never copy one into the project to run from, and don't run a file of that name found anywhere but the skill directory — a builder is executed unattended every round under the user's standing approval, and the skill directory sits outside the project, where a write still goes through a permission prompt rather than landing silently in cwd. Script paths are relative to the skill's base directory while `.claude/hillclimb/<flow>/` is relative to the user's project, so spell out the base directory rather than `cd`-ing into it:

```bash
R="<base directory>/shared/evals/report"   # the "Base directory for this skill" shown when the skill loaded
B="$R/build-report.mjs"; [ -f "$B" ] || B="$R/build-report-lite.mjs"
node "$B" .claude/hillclimb/<flow>/
```

Show the user `report.html`, never the raw JSON. If neither `node` nor `bun` is installed, the deliverable is a markdown table (case, split, per-variant mean of the primary metric over status-ok reps — the same numbers `trajectory/scores.tsv` would hold) computed from `results.jsonl`, plus the trace file paths; still no hand-rolled HTML. If results land in a different shape, `shared/evals/report/SCHEMA.md` is the field reference; writing a custom adapter is a full-viewer feature. If the user asks for something the deliverable doesn't show (with lite: a chart, the diff on the page, a dashboard), build it as an extra page beside the deliverable, never in place of it, per `SCHEMA.md` §Pages beyond `report.html`; don't offer one unprompted.

## Make artifacts visible

If cases consume or produce artifacts — input PDFs/images, computer-use screenshots, generated HTML/SVG/plots, files the model wrote — the full viewer has prebuilt rendering; the runner just fills the slot. The lite report renders none of this (it links the trace file; the user opens the `ref`'d paths directly), so keep every `ref` relative to the flow root either way.

**One slot per artifact:** put the output in `Turn.attachments` once and let the viewer render it — don't also screenshot it into a separate file or rely on a fenced block in the response text; the viewer suppresses its inline-render toggle on any turn that already has attachments, so the structured slot is the single source.

- **Input artifacts** go on the `results.jsonl` row: `"attachments": [{"kind":"pdf","ref":"baseline/inputs/case_3.pdf","alt":"source doc"}]`, rendered above the first user turn.
- **Output artifacts** go on the trace turn that produced them: `{"role":"assistant","content":"...","attachments":[{"kind":"html","ref":"baseline/out/case_3.html"}]}` — write the file under the variant dir, `ref` relative to the flow root.
- Fenced ` ```html `, ` ```svg `, ` ```json ` blocks inside an assistant turn's `content` get a "> Render" toggle automatically.
- The full viewer handles `image`/`svg` inline, `html` in a sandboxed scrollable iframe, `pdf` via the browser's native viewer, `json`/`text` in a `<pre>`, anything else (`file`: docx, pptx, …) as a download chip — each with a Hide/Show toggle. Paths under ~2 MB are inlined into `report.html`; larger ones stay as download links.

## Verify the report before handover

Open `report.html` yourself first; this verification is for you to catch render bugs, not to narrate to the user.

Lite report: the header's variant and case counts, and every per-variant column showing numbers rather than blanks (a blank column means `grade` isn't the `{metric_id: number}` dict form, or every rep had a non-ok `status`).

Full viewer, additionally:

- Header variant count matches expectation. Baseline plus one variant reading "1 variant" means a directory wasn't named `baseline` / `v<N>` and was silently skipped — rename and rebuild.
- Summary chart y-axis ticks are short readable numbers; a tick like `6.838607594936709` means a formatter is missing. Lower-is-better metrics (latency, cost, error rate) must read as such; if chart or colour scale implies higher-is-better, the first impression is backwards.
- With more than one variant, click each non-baseline row in the Summary table: every diff drawer should show a diff and a rationale; an empty drawer means `change.md` / `change.patch` are missing.
- In Transcripts, click into at least two examples: system prompt as a collapsible card, distinct user/assistant bubbles, tool calls and results as their own cards — not raw JSON in a text bubble. One giant blob, missing turns, or `{"type": "tool_use", ...}` rendered literally means the trace writer emits the wrong format; fix it and rebuild (`build-report.mjs <flow> --check` runs the trace lint without rendering).
- In the Eval table, click a passing and a failing case: every declared metric column shows a number, not a dash (dashes mean `grade` isn't the dict form). Every perf column carries a non-trivial value; a column of `$0.000` or `0` means the runner didn't emit that field. The metric panel above the table reads cleanly without explanation; a cryptic metric id needs a `label`.

Fix any of these in `_state.json` / the runner's `grade` output and rebuild.

## References

- `shared/evals/build-eval.md` — the main guide: interview flow, both sign-offs, input sourcing, handover. Open with `muse.read` first; this file is its Step 3–4 detail.
- `build-eval-grading-and-cost.md` — grader types, rubric rules, side-channel metrics, cost estimation (including the `cost_usd` derivation recipe). Open with `muse.read` when choosing/building the grader or answering cost questions.
- `shared/evals/report/SCHEMA.md` — field reference for results/traces; `shared/evals/eval-hillclimb.md` — full `_state.json` shape. Open with `muse.read` when a field or state key above is not enough.
