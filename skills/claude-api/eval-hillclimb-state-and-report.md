# Hill-climb state, split, and report detail

Detail for `shared/evals/eval-hillclimb.md` Step 3 and the recording part of Step 4. Open it before creating the flow directory, writing or adapting a runner, splitting cases, or regenerating `report.html`. The `_state.json` shape itself stays in the main guide.

## Flow directory

Keep the user's existing results directory and layout if a prior eval has one; what matters is per-case data from Step 0 (full transcript, `model`, `usage`, grade dict, all from the same model call). Otherwise create `.claude/hillclimb/<flow-name>/`, or wherever fits the repo. The report generator reads this tree directly, so names and fields are an exact contract:

```
.claude/hillclimb/<flow>/
  _state.json            # loop state + report config (main guide, Step 3)
  metrics.md             # free-text rubric: what each metric means; full viewer renders it
  narrative.md           # running exec summary, rewritten after every round; final in Step 5
  trajectory/
    scores.tsv           # derived by report builder: per-case mean primary metric, one column per round
  baseline/
    results.jsonl        # one JSON object per (case, rep)
    summary.json         # per-variant header
    traces/<id>_rep<k>.json
  v1/
    change.md            # what changed and why (from the analyzer)
    change.patch         # actual diff applied to the codebase
    results.jsonl  summary.json  traces/<id>_rep<k>.json
  v2/ ...
```

Write state after every round, not at the end, so an interrupted session can read `_state.json` and the `vN/` directories and resume exactly. If the proposer/analyzer runs as its own long-lived session, its working artifacts — traces and scores it was handed, its rationale — belong under the flow directory too. If the session or machine is ephemeral (CI runner, remote session), copy each round's `vN/` to storage that survives it. A number you report, including privately authored held-out cases and their raw results, must land in this `vN/` layout, never only in a run log.

## `results.jsonl`

One line per case per rep, appended as each case completes so a crash does not lose finished work:

```json
{ "prompt_id": "case_17", "rep": 0, "prompt": "...full prompt text...",
  "tags": ["topic-a", "hard"],
  "grade": {"pass": 1, "quality": 7.2, "verbosity": 3.0},
  "explanation": {"quality": "Cites two sources; balanced."},
  "model": "claude-opus-5-6",
  "latency_s": 12.4,
  "tool_calls": 2, "web_searches": 1,
  "usage": {"input_tokens": 1200, "output_tokens": 480} }
```

- `grade` may be a bool, a number, or a `{metric_id: number}` dict; `explanation` is an optional `{metric_id: "judge reasoning"}` sibling for judge-kind metrics. Put the full prompt text in `prompt` (the report shows it). `tags` is ordered; `tags[0]` is the primary grouping key.
- Record `model` from the response, not config. `cost_usd` is derived from each row's `model` × `usage` (plus `judge_model` × `judge_usage` when present), so a model swap cannot carry a stale rate and the runner does not compute cost. The full viewer derives it when on disk; otherwise compute `cost_usd` per row yourself with the recipe in `shared/evals/build-eval.md` § Before the first paid call ("If the user asks what this will cost": Current Models prices in `SKILL.md`; cache writes 1.25× input, cache reads 0.1× input). That is where the status table's `$/run` and `spend` come from.
- The adapter is forgiving: `prompt_id` may be spelled `id` or `case_id`, and if `_state.json` omits `metrics` they are inferred from the union of grade keys. Perf keys are read by exact name.
- Optional per-row keys: `attachments` (list of `{kind: "image"|"file"|"url", ref, alt?}` shown with the prompt) and `meta` (arbitrary dict surfaced in the transcript header).
- Cumulative spend is `sum(cost_usd)` over every `vN/results.jsonl` plus billed `usage` on failed attempts in each variant's `errors.jsonl` sidecar — failed spend is still spend — never a maintained counter. Infra health per round (retries, timeouts, served-model mismatches) lives in `errors.jsonl`; a round whose error profile differs grossly from baseline is void-and-rerun, not a comparable data point.

## `summary.json` and traces

`summary.json` is a per-variant header for the report, not aggregate stats (the report recomputes those from `results.jsonl`). All fields optional; `target` is `"system_prompt" | "skill" | "tools" | "code"`:

```json
{ "description": "Enable web_search tool",
  "target": "system_prompt",
  "suspicious": "val lift not replicated on a second seed" }
```

Record a judge-gaming concern as a one-line `suspicious` string here so it stays attached to the variant (full viewer shows a warning badge).

`traces/<id>_rep<k>.json` is the verbatim conversation as a JSON list of `{role, content, thinking?, name?}` turns, `role` in `system | user | assistant | tool_call | tool_result`. Write a trace for every case, test included — the train/test wall is enforced at analyzer hand-off, not by withholding test traces from disk, which the report and Step 5 before/after pairs need. Per-round trace files let the analyzer diff `baseline/traces/case_17_rep0.json` against `v2/traces/case_17_rep0.json`. `trajectory/scores.tsv` (one row per case, one column per round, cell = mean primary-metric score) is derived by the report builder, full or lite identically, so the runner does not write it and it cannot drift.

Do not embed raw base64 or binary blobs in trace text. Write each image/binary payload to a sidecar file and put a markdown reference where it appeared — `![](<path from flow root>)` for an image, a link otherwise — so the report shows a thumbnail and the analyzer can open the real file. Fall back to `<[binary: 12kB]>` only when the payload is not worth keeping.

## Making artifacts visible

If the flow consumes or produces visual or structured artifacts (input images/PDFs, computer-use screenshots, generated HTML/SVG/plots, files the model wrote), a human reviewing a case must see them, not just a filename — rendered in the Transcripts tab with the full viewer, opened from the referenced path otherwise. The runner fills prebuilt slots:

- **Input artifacts**, on the `results.jsonl` row: `"attachments": [{"kind":"pdf","ref":"baseline/inputs/case_3.pdf","alt":"source doc"}]` — renders above the first user turn.
- **Output artifacts**, on the trace turn that produced them: `{"role":"assistant","content":"...","attachments":[{"kind":"html","ref":"v2/out/case_3.html"}]}` — renders below that turn. Write the artifact under the variant dir and `ref` it relative to the flow root.
- **Rich content in response text**: fenced `html`, `svg`, `json` blocks in an assistant turn's `content` get a "> Render" toggle automatically.

The full viewer renders `image`/`svg` inline, `html` in a sandboxed scrollable iframe, `pdf` in the browser's native viewer, `json`/`text` in a `<pre>`, each with Hide/Show; anything else (`file`: docx, pptx, ...) is a download chip. Paths under ~2 MB are inlined into `report.html`; larger stay as download links. One slot per artifact: a turn with `attachments` suppresses its inline-render toggle for fenced blocks, so put output in `attachments` once and keep response text plain source. The lite report renders none of this — it links each trace file and the `ref`'d files are opened directly — so keep every `ref` relative to the flow root either way. If the viewer does not cover a need, edit `shared/evals/report/frontend/atoms.jsx` (`ArtifactView`) and rebuild via `shared/evals/report/frontend/scripts/build.sh` (frontend sources are not extracted with this skill).

## Split and reps

The analyzer reads transcripts to propose changes and will fix the cases it sees; the reported score must come from cases it never read. Pick the lightest structure that gives a trustworthy held-out number:

- **Default — train/test.** Train transcripts are read each round. Test is scored every round, never opened by the analyzer, picks the winning round, and is the headline. Draw the split at random, stratified by `tags[0]`, never by baseline score. Train needs enough failures to show a pattern (a handful to a couple dozen), obtained by making train big enough, not hand-picking the worst cases: a low-score train slice means the analyzer sees only pathological cases, tunes for the tail, and those cases regress toward the mean on re-run — healthy train gain with flat test is the signature. After baseline, check train and test means agree within noise; if not, re-draw before round 1. The analyzer may still focus on failures within train.
- **Small set, or a cross-case metric** (pairwise ordering, ranking — anything that fragments inside a slice): do not split. Score the whole set every round, lean on reps to tighten noise, and have the analyzer read a few targeted failure transcripts rather than a fixed slice. Label per-round scores **directional**: improvement holding across reps is real signal, but with no held-out set the headline is an iterate-on number, not a publish number.
- **Large set (~150+ cases)** wanting a final number untouched by round selection: optionally carve a third validation slice, scored each round to pick the winner, and hold test back until the end. For most evals the bookkeeping is not worth it.

Be honest about what the split can tell them. For a binary pass rate the 95% CI half-width is roughly `1/sqrt(n·reps)` — 25 test cases at 2 reps is about ±14 points, 50 at 2 reps about ±10 — so show that number for their set and let them choose; reps and test size are two knobs on the same dial. Record IDs in `_state.json` exactly as they appear in `baseline/results.jsonl`'s `prompt_id` (a runner that sanitizes IDs for file paths keys rows on the sanitized form), fix the split once, and do not change it.

Reps per prompt is the other knob: outputs vary run to run and repeating tightens the estimate, especially on a small set or when the Step 2 budget has room. Offer it and let the user pick; if more than one, record "k of N reps passed" rather than a single pass/fail. Do not default silently either way. Reps tighten only the noise they re-sample — a runner reusing a once-built generated artifact across reps leaves build variance untouched (main guide Step 0.5 rebuild check).

## Ground-truth isolation

Reference answers, rubrics, and expected outputs must not be reachable from the model under test's context: not its system prompt, not a tool result, not a file its code-execution or bash tool can open, not a fixture its container mounts. Keep them in the grader only, structurally — "don't look at the answers" in a prompt is not a defense, and an agent under optimization pressure will find a `cat evals.json` that wins without playing. If the existing eval stores prompts and answers in the same file, split it before the first round. If the eval derives from a public benchmark and the agent has web/network tools, answers are reachable through the internet (public mirrors often include solutions): screen every passing transcript for fetches of the benchmark repo or solution mirrors, consider blocking egress to them, treat a pass accompanied by a solution-hosting fetch as invalid, and do not assume an automated contamination check catches it.

## Baseline and fingerprint

Run the unmodified app across the full set at the chosen rep count into `baseline/` and `_state.json`. Record an environment fingerprint with it — repo commit, lockfile hash, local patches or stubs, disabled tools, model id — and re-verify before each round: a changed fingerprint means re-baseline, because the comparison is broken either way. Pin the runner and its dependencies for the whole loop and verify execution semantics you depend on from run artifacts (e.g. one environment per case); if the serving platform or harness changes semantics mid-run (environment reuse, batching, defaults), rounds stop being comparable.

If time or an environment change later separates baseline from a round, score a no-change control alongside the candidate and gate against the control, not the stale baseline — identical-code drift of a few points between measurement days is common. Where a stochastic build sits between lever and score, the control must re-run the build, not just the scorer. The control also estimates the same-environment flip rate for free; do not set a keep gate inside that noise floor.

You may run the report builder on the flow directory after baseline: with only a single variant on disk (just `baseline/`, or no `_state.json` yet) the full viewer shows only the Evals and Transcripts tabs; Summary auto-hides until a second variant exists.

## Report builder and status record

After each round's runner has exited — not while it is still appending, since the partial variant would show scores from however many cases landed (full viewer badges `N/M cases`, lite shows the lower count; publish neither) — regenerate the HTML report: `shared/evals/report/build-report.mjs` when on disk, else `shared/evals/report/build-report-lite.mjs` (paths relative to this skill's base directory), with `node` or `bun`; the selection line and no-runtime fallback are in `shared/evals/build-eval.md` § Report builder. The full viewer writes a self-contained `report.html` (exec-summary table, trend charts, side-by-side transcript comparison, per-round diffs); the lite builder writes a summary table plus per-case primary-metric rows linking each trace. Both write `trajectory/scores.tsv` and read the same files you just wrote, so there is nothing extra to produce.

The report is for when the user wants it, not news: give its path once after baseline and again in the final summary, end each round's status message with the path as a bare last line, and otherwise do not bring it up — no remarks on size, notes, or that they should open it — unless the build exits non-zero or they ask. If they ask for more than it shows (with lite: a chart, the diff on the page, a dashboard), build that as an extra page beside `report.html`, never in place of it, per `shared/evals/report/SCHEMA.md` § Pages beyond `report.html`; do not offer one unprompted. Full-viewer extras: `build-report.mjs <flow> --check` flags common trace-format mistakes without rendering; `build-report.mjs --index .claude/hillclimb/` writes an `index.html` linking every child flow when several run in parallel; a differently shaped run directory takes a small adapter per `shared/evals/report/SCHEMA.md` — typically a few dozen lines assembling `Turn[]` from raw content blocks, computing `RepResult.perf` from `usage`, declaring metrics — handed to `render()` directly.

Before pointing the user at a new round, re-apply the Step 0.5 spot-checks to its row in the status table and, with the full viewer, the Summary tab: every metric and perf column present, plausible, and consistent with the change. A `$0.00` cost, `0.0s` latency (or missing `usage`/`latency_s` behind them), or a column that did not move as the change predicts is a runner bug, not a result. Spot-check one transcript renders as distinct turn cards, not a single text blob (full), or that a linked trace is a JSON list of `{role, content}` turns (lite).

Every metric informing your recommendation must be on the record — rows, status table, report — before you make the call. If a scratch-script metric computed mid-loop changes which variant you would pick, stop and fold it in: add it to the runner's grader so every row carries it, declare it in `_state.json` under `metrics`, re-grade existing variants in place, rebuild report and status table, then recommend. The user must be able to verify every number behind the recommendation from the flow directory alone (`report.html`, `narrative.md`, `vN/` files) without chat history. For inherently aggregate metrics (inter-rep consistency, anything across cases rather than per-row), put a per-variant comparison table in `metrics.md` so the record carries it, not just prose.

After every round, write the status table at the top of `narrative.md` and keep it current — the per-round record on disk even when headless — then report in chat a one-line headline ("v3 test 0.71 -> 0.74, change: <one line>"). With the full viewer, follow with a pointer to `report.html#tab=summary` instead of the table (Summary is that table, sortable, diff drawer one click away). With lite, which shows only the primary metric, paste the markdown table under the headline, since it carries guardrail, perf, `$/run`, and `spend`. Row layout:

| round | change (one line) | test | train | s/turn | out toks | tool calls | $/run | spend |
|-------|-------------------|------|-------|--------|----------|------------|-------|-------|
| 0 | baseline | 0.62 | 0.60 | 19.8 | 480 | 3.1 | $2.60 | 2.60 |
| 1 | when-to-search rule | 0.70 | 0.73 | 19.5 | 492 (1.0×) | 4.2 (1.4×) (up) | $2.97 (1.1×) | 9.70 |
| 2 | effort=medium | 0.68 | 0.71 | 11.2 | 310 (0.6×) (down) | 3.0 (1.0×) | $1.40 (0.5×) (down) | 12.90 |

Best so far: round 1 (test 0.70). Next: combine round-1 rule with `effort=medium` and re-check latency.

Also rewrite `narrative.md` after each round: a running exec summary of every harness change and its effect, not just this round's. Read all `vN/change.md` rationales and `vN/summary.json` results and write one short paragraph saying which variant is winning and why, in terms of the changes ("v4 has the best recall, but v3's prompt tightening traded a little recall for precision and nets the higher overall score"). Overwrite wholesale — a snapshot of the story so far, not an append-only log — keeping the status table above the paragraph. The full viewer's NARRATIVE panel renders it; without the full viewer it is the file to open. Either way the user or a resumed session can read the state of play in one screen.
