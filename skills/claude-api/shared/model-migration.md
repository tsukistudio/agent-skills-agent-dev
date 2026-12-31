# Model Migration Guide

> **If you arrived via `/claude-api migrate`:** this is the right file. Execute the steps below in order - do not summarize them back to the user. Start with Step 0 (confirm scope) before touching any file.

How to move existing code to newer Claude models. Covers breaking changes, deprecated parameters, and replacements for retired models.

For the latest, authoritative version, fetch the per-model guide: the **Migration Guide** URL in `shared/live-sources.md` lists them, and the Claude Fable 5.2 and Claude Mythos 5.2 guide is `https://platform.claude.com/docs/en/models/fable-5-2/migration-guide.md`. Use this file for the consolidated, skill-resident reference; fall back to the live docs whenever a model launch or breaking change may have shifted the picture.

Read Step 0 and Step 1 first - they apply to every migration. Then read the foundations detail file when picking a target or translating syntax, and the detail file for every layer from the source model to the target (see Detail Files at the end), applying each layered section in order when jumping versions: the destination table in the foundations detail file says which sections a given source model needs, and each per-target detail file states what it replaces in the layered sections it builds on. If `-fast` strings appear, also read the Fast Mode section in `model-migration-opus-4-7.md`, whatever the target. Cross-references of the form `§ Migrating to X` in the detail files resolve through the Detail Files list. After the detail files, come back here for Explain every change you make, Verify the Migration, and Ground the migration with an eval.

---

## Step 0: Confirm the migration scope

**Before any Write, Edit, or MultiEdit call, confirm the scope.** If the user's request does not explicitly name a single file, a specific directory, or an explicit file list, **ask first - do not start editing**. This is non-negotiable: even imperative-sounding requests like "migrate my codebase", "move my project to X", "upgrade to Sonnet 4.6", or bare "migrate to Opus 4.7" leave the scope ambiguous and require a clarifying question. Phrases like "my project", "my code", "my codebase", "the whole thing", "everywhere", or "across the repo" are **ambiguous, not directive** - they tell you *what* to do but not *where*. Ask before doing.

Offer the common scopes explicitly and wait for the answer before touching any file:

1. The entire working directory
2. A specific subdirectory (e.g. `src/`, `app/`, `services/billing/`)
3. A specific file or a list of files

Surface this as a single clarifying question so the user can answer in one turn. **Proceed without asking only when the scope is already unambiguous** - the user named an exact file ("migrate `extract.py` to Sonnet 4.6"), pointed at a specific directory ("migrate everything under `services/billing/` to Opus 4.6"), listed specific files ("update `a.py` and `b.py`"), or already answered the scope question in an earlier turn. If you can answer the question "which files is this change going to touch?" with a precise list from the prompt alone, proceed. If not, ask.

**Worked example.** If the user says *"Move my project to Opus 4.6. I want adaptive thinking everywhere it makes sense."* you do not know whether "my project" means the whole working directory, just `src/`, just the production code, or something else - the `everywhere` makes the intent clear (update every call site *within scope*) but the scope itself is still not defined. Do not start editing. Respond with:

> Before I start editing, can you confirm the scope? I can migrate:
> 1. Every `.py` file in the working directory
> 2. Just the files under `src/` (production code)
> 3. A specific subdirectory or list of files you name
>
> Which one?

Then wait for the answer. The same applies to *"Migrate to Opus 4.7"* and bare *"Help me upgrade to Sonnet 4.6"* - ask before editing.

**Sizing the scope question (large repos).** Before asking, get a per-directory count so the user can pick concretely:

```sh
rg -l "<old-model-id>" --type-not md | cut -d/ -f1 | sort | uniq -c | sort -rn
```

Present the breakdown in your scope question (e.g. *"Found 217 references across 3 directories: api/ (130), api-go/ (62), routing/ (25). Which to migrate?"*). Also confirm `git status` is clean before surveying - unexpected modifications mean a concurrent process; stop and investigate before proceeding.

**Replace whole IDs, not prefixes.** `claude-fable-5` is the start of `claude-fable-5-1` and `claude-fable-5-2`; `claude-mythos-5`, `claude-opus-5` and `claude-sonnet-5` are also the start of longer IDs. A plain find-and-replace of one of these four corrupts the longer IDs, including IDs already migrated. Search for these four only where no ID character follows, as in `rg 'claude-fable-5([^-0-9a-z]|$)'`, and use the same pattern in the count command above. That pattern also matches the character after the ID, so a replace must put that character back. Do the same for `claude-opus-5-5`, which is the start of `claude-opus-5-5-fast`.

---

## Step 1: Classify each file

Not every file that contains the old model ID is a **caller** of the API. Before editing, classify each file into one of these buckets - the right action differs:

| # | Bucket | What it looks like | Action |
|---|---|---|---|
| 1 | **Calls the API/SDK** | `client.messages.create(model=...)`, `anthropic.Anthropic()`, request payloads | Swap the model ID **and** apply the breaking-change checklist for the target version (in that model's detail file). |
| 2 | **Defines or serves the model** | Model registries, OpenAPI specs, routing/queue configs, model-policy enums, generated catalogs | The old entry **stays** (the model is still served). Ask whether to (a) add the new model alongside, (b) leave alone, or (c) retire the old model - never blind-replace. **If you can't ask, default to (a): add the new model alongside and flag it** - replacing would de-register a model that's still in production. |
| 3 | **References the ID as an opaque string** | UI fallback constants, capability-gate substring checks, generic test fixtures, label parsers, env defaults | Usually swap the string and verify any parser/regex/substring match handles the new ID - but check the sub-cases below first. |
| 4 | **Suffixed variant ID** | `claude-<model>-<suffix>` like `-fast`, `-1024k`, `-200k`, `[1m]`, dated snapshots | These are deployment/routing identifiers, not the public model ID. **Do not assume a new-model equivalent exists.** Verify in the registry first; if absent, leave the string alone and flag it. **Exception: `-fast` strings (e.g. `claude-opus-4-6-fast`) are handled by the Fast Mode section in `model-migration-opus-4-7.md`**, which rewrites them to Claude Opus 5.5 plus `speed="fast"` rather than leaving them in place; a caller moving to Claude Fable 5.2 or Claude Mythos 5.2 can keep fast mode only where SKILL.md -> Fast Mode allows it. `claude-opus-5-5-fast` (hosted on Azure), `claude-fable-5-2-fast` and `claude-mythos-5-2-fast` (both hosted on Anthropic) are not retired strings: they are the fast mode models on Microsoft Foundry, so leave them alone. |

**Bucket 3 sub-cases - before swapping a string reference, check:**

- **Capability gate** (e.g. `if 'opus-4-6' in model_id:` enables a feature) -> **add the new ID alongside**, don't replace. The old model is still served and still has the capability, so replacing would silently disable the feature for any old-model traffic that still flows through. If you know no old-model traffic will hit this gate (single-caller codebase fully migrating), replacing is fine; if unsure, add alongside. A gate that matches part of an ID also catches longer IDs: `'claude-fable-5' in model_id` is true for every Fable, and `'claude-opus-5' in model_id` is true for `claude-opus-5-6` and `claude-opus-5-5`, so compare the whole ID, after removing anything up to and including `anthropic.`.
- **Registry-assert test** (e.g. `assert "claude-X" in supported_models`, `test_X_has_N_clusters`) -> **add an assertion for the new model alongside; keep the old one.** The old model is still served, so its assertion stays valid - but the registry should also include the new model, so assert that too. Heuristic: if the test references multiple model versions in a list, it's a registry test; if one model in a struct compared only to itself, it's a generic fixture.
- **Frozen / generated snapshot** -> **regenerate**, don't hand-edit.
- **Coupled to a definer** (e.g. an integration test that passes model authorization via a shared `conftest` seed list, or asserts on a billing-tier / rate-limit-group enum or a generated SKU/pricing catalog) -> **verify the definer has a new-model entry first.** If not, add a seed entry (reusing the nearest existing tier as a placeholder); if you can't confidently do that, ask the user how to populate the definer. **Do not skip the test.** Swapping without populating the definer will make the test fail at runtime.

When migrating tests specifically: breaking parameters (`temperature`, `top_p`, `budget_tokens`) are usually absent - test fixtures rarely set sampling params on placeholder models. The breaking-change scan is still required, but expect mostly clean results.

**Find intentionally-flagged sync points first.** Many codebases tag spots that must change at every model launch with comment markers like `MODEL LAUNCH`, `KEEP IN SYNC`, `@model-update`, or similar. Grep for whatever convention the repo uses *before* the broad model-ID grep - those markers point at the load-bearing changes.

---

## Explain every change you make

Migration edits often look arbitrary to a user who hasn't read the release notes - a removed `temperature`, a deleted prefill, a rewritten system-prompt sentence. **For each edit, tell the user what you changed and why**, tied to the specific API or behavioral change that motivates it. Do this in your summary as you work, not just at the end.

Be especially explicit about **system-prompt edits**. Users are rightly protective of their prompts, and prompt-tuning changes are judgment calls (not hard API requirements). For any prompt edit:

- Quote the before and after text.
- State the behavioral shift that motivates it (e.g. *"Opus 4.7 calibrates response length to task complexity, so I added an explicit length instruction"*, or *"4.6 follows instructions more literally, so 'CRITICAL: YOU MUST use the search tool' will now overtrigger - softened to 'Use the search tool when...'"*).
- Make clear which prompt edits are **optional tuning** (tone, length, subagent guidance) versus which code edits are **required to avoid a 400** (sampling params, `budget_tokens`, prefills). Never present an optional prompt change as mandatory.

If you're applying several prompt-tuning edits at once, offer them as a short list the user can accept or decline item-by-item rather than silently rewriting their system prompt.

---

## Verify the Migration

After updating, spot-check that the new model is actually being used. Replace `YOUR_TARGET_MODEL` with the model string you migrated to (e.g. `claude-fable-5-2`, `claude-fable-5-1`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-haiku-5-5`, `claude-haiku-4-5`) and keep the assertion prefix in sync:

```python
YOUR_TARGET_MODEL = "claude-opus-5-6"  # or "claude-opus-5", "claude-opus-4-7", "claude-sonnet-5-6", "claude-sonnet-5", "claude-sonnet-4-6", "claude-haiku-5-5", "claude-haiku-4-5"
response = client.messages.create(model=YOUR_TARGET_MODEL, max_tokens=64, messages=[...])
assert response.model.startswith(YOUR_TARGET_MODEL), response.model
```

Prefix collision: `claude-opus-5-6` and `claude-opus-5-5` start with `claude-opus-5`, so when your target is `claude-opus-5`, also assert `not response.model.startswith(("claude-opus-5-6", "claude-opus-5-5"))`. The same holds for `claude-sonnet-5` with `claude-sonnet-5-6` and `claude-sonnet-5-5`. And for Fable: `claude-fable-5-2` and `claude-fable-5-1` both start with `claude-fable-5`, so compare the whole ID. For a Fable target, replace the `startswith` assert: `import re`, then `assert re.sub(r"-\d{8}$", "", response.model) == YOUR_TARGET_MODEL, response.model`. The same goes for the Mythos ids.

For capability deltas (vision, structured outputs, effort support), query the Models API, where the platform has it (see `shared/platform-availability.md`). It doesn't report rate limits or prices: rate limits are on the Console's Rate limits page, and prices are in `shared/models.md`.

```python
m = client.models.retrieve(YOUR_TARGET_MODEL)
m.max_input_tokens, m.max_tokens
m.capabilities and m.capabilities.effort.max.supported
```

See `shared/models.md` for the full capability lookup pattern.

---

## Ground the migration with an eval

A spot-check confirms the new model answers; it doesn't confirm the app still behaves the way the user wants. When the user reports a behavioral regression on the new model - e.g. *"it refuses things the old one handled fine"*, *"tool calls dropped off after the swap"*, *"responses got twice as long"* - don't tune the prompt by feel. Read `shared/evals/build-eval.md` and build a small eval that captures the regression, then read `shared/evals/eval-hillclimb.md` to iterate the prompt or harness against that eval until the score moves. Grounding the fix in an eval keeps the migration decision honest and leaves the user with a regression test for the next model swap.

## Detail Files

Open with `muse.read`. Paths are relative to `~/workspace/custom-skills/claude-api/`.

- `model-migration-foundations.md` — Per-SDK Syntax Reference (translate the Python examples to TypeScript / Go / Ruby / Java / C# / PHP); Before You Migrate; Destination Models (picking a target, and which layered sections each source needs); Retired and Deprecated model replacements; Model-ID Rename Quick Reference, including Amazon Bedrock IDs and Claude Platform on AWS. Read when picking a target or translating syntax.
- `model-migration-4-6.md` — Migrating to Opus 4.6 / Sonnet 4.6 and from 3.x / 4.0 / 4.1: adaptive thinking, prefill removal, effort defaults, beta headers to remove, prompt-behavior changes, and the 4.6 checklist.
- `model-migration-opus-4-7.md` — Migrating to Opus 4.7: breaking changes, silent defaults, task budgets, fast mode, behavioral shifts, checklist.
- `model-migration-opus-4-8.md` — Migrating to Opus 4.8: no new breaking changes, mid-session system prompts, behavioral re-tuning, checklist.
- `model-migration-opus-5.md` — Migrating to Claude Opus 5: thinking on by default and effort-gated disabling, disabled-thinking failure modes, fallbacks, mid-conversation tool changes, verbosity/over-verification/scope re-tuning, checklist.
- `model-migration-sonnet-5.md` — Migrating to Claude Sonnet 5: adaptive thinking on by default, non-default sampling params 400, new tokenizer, `xhigh` effort, high-res vision, behavioral re-tuning, checklist.
- `model-migration-fable-5-1-api.md` — Open when migrating to Claude Fable 5.1 / Claude Mythos 5.1 from an Opus model or Mythos Preview (and as the base layer for Claude Fable 5.2): always-on thinking, raw chain of thought never returned, refusal handling and fallbacks, data retention.
- `model-migration-fable-5-1-behavior.md` — Claude Fable 5.1 behavioral shifts, long-running agent recommendations, and checklist. Read after the API file.
- `model-migration-fable-5-1-from-5-breaking.md` — Open when migrating to Claude Fable 5.1 from Claude Fable 5 / Claude Mythos 5 (or on top of the API file when coming from Opus), breaking changes: forced `tool_choice` 400s; preserved thinking (model-bound blocks and the history-editing check, three-step audit, append-only replacements).
- `model-migration-fable-5-1-from-5-features.md` — Same move, features: per-message effort, append-only per-turn reminders, `display: "updates"` progress updates, cheaper cache reads, coming from Claude Opus 5, Claude Mythos 5.1.
- `model-migration-fable-5-1-from-5-behavior.md` — Same move, behavioral re-tuning and checklist.
- `model-migration-opus-5-5.md` — Migrating to Claude Opus 5.5: thinking can't be disabled, forced `tool_choice` 400s, preserved thinking, computer use via the toolset, progress updates as thinking blocks, default effort `medium`, broader classifiers, effort tuning, checklist.
- `model-migration-sonnet-5-5.md` — Migrating to Claude Sonnet 5.5: `disabled` thinking 400s (`between_tools` instead), forced `tool_choice` 400s, preserved thinking, computer use via the toolset, fewer advisor pairings, progress updates, recalibrated effort, five refusal categories, checklist.
- `model-migration-haiku-5-5.md` — Migrating to Claude Haiku 5.5: `budget_tokens` 400s (adaptive only, on by default), non-default sampling params 400, prefill 400, computer use via the toolset, history-editing check, newer tokenizer, account-bound thinking blocks, `effort` default `medium`, safeguard refusals with no server-side fallback, 1M context / 128K output, checklist.
- `model-migration-fable-5-2-api.md` — Migrating to Claude Fable 5.2 / Claude Mythos 5.2 (API), layered on the Claude Fable 5.1 detail files (the API and behavior files, and the three from-Claude-Fable-5 files): history-editing check on every account, earlier models can't read its thinking blocks, `computer_20251124` rejected outside Amazon Bedrock, advisor pairing, lower price, effort.
- `model-migration-fable-5-2-behavior.md` — Claude Fable 5.2 behavioral shifts, prompting guidance, and checklist. Read after the API file.
- `model-migration-opus-sonnet-5-6.md` — Migrating to Claude Opus 5.6 (`schema_enforcement_failed` and stricter schemas, history-editing check on every account, model- and account-bound thinking blocks, no fast mode unless the docs list it, no 300K batch output or `computer_20251124` even on Amazon Bedrock, thinking text doesn't stream, prompting, checklist), then Claude Sonnet 5.6 (the same API changes, `between_tools` 400s, advisor pairing, default effort `medium`, prompting, checklist).
