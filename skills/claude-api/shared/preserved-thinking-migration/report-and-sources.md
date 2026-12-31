# Preserved Thinking - Report Skeleton and Sources (Step 4)

> **Detail for `shared/preserved-thinking-migration.md`.** Step numbers refer to that guide. Open only when that guide sends you here.

## Deliverables in full

1. **The break profile and plan**: the Step 0 assumptions (scope, traffic classes, platform and model, enforcement status, quality bar), the Step 2 baseline (share of conversations with a break, first-break turn distribution, replayed-thinking coverage of the slice), and the causes found - each with its `pattern`, its site in the code, whether it is deliberate, and the turns of reasoning it costs - ranked by reasoning lost. Causes with no append-only form are listed as *measured and decided*, with the setting chosen.

2. **The changes**: one diff per cause, in the order proposed (and applied, when the user asked for that), each tagged *applied and measured* (break share and first-break turn before and after; Arm 3 score where the eval exists), *proposed* (with the expected effect), or *needs an eval* (the behavior-affecting kinds without one, safety fixes aside). Plus the production setting chosen (`"error"` or `"drop_block"`) as its own, last, explicitly approved diff - applied only once the slice is clean for the fixed causes, and never `"error"` while an unfixed cause remains - where it is set, the CI replay, and the alert. "No changes recommended" - the slice replayed thinking on most turns and nothing was dropped - is a successful outcome; say it plainly.

## Report skeleton

Section order and required columns - keep the rest flexible:

- **Scope / traffic classes / platform and model / enforcement status / quality bar** (Step 0)
- **Baseline** - conversations with a break (share), first-break turn (median and range), replayed-thinking coverage of the slice (Step 2)
- **Causes found** - table columns: `Pattern | Site (file:line) | Traffic class | Deliberate? | Conversations affected | First-break turn | Reasoning lost (turns)` - captioned "ranked by reasoning lost"
- **Changes** - one diff per cause, numbered in application order, each tagged *applied and measured* / *proposed* / *needs an eval*, with before-and-after break share
- **Causes measured and decided** - shapes with no append-only form: what was measured, the cost of keeping it, the setting chosen
- **Reasoning lost by routing** - conversations routed to a model that cannot read their thinking (`model_binding_mismatch`), the turns affected, and the routing decision recommended
- **Production setting, CI replay, alert** - what was set where
- **Next step / approvals needed** - measurement budget, eval prerequisite, or "no changes recommended"

## Sources and live references

Facts about the check, the request fields, and the response surfaces in the guide are snapshots; the pages win where they differ. Fetch them when the user needs the full write-ups or current availability:

- **Preserved thinking** - the platform guide (`https://platform.claude.com/docs/en/build-with-claude/preserved-thinking`), on model switches and non-Claude turns, and its pages `/prefix-checks` (the check, `prefix_mismatch_behavior`, `input_transformations`, the result by model), `/fix-bound-to-a-different-conversation` (`#drop-block-cost`) and `/change-tools-or-instructions` (`#saved-sessions`, `#tool-changes` for Step 3's tool recipe, `#server-side-trimming-details` for Tier 3).
- **The Claude Fable 5.2 migration guide** (`https://platform.claude.com/docs/en/models/fable-5-2/migration-guide`): the every-account rule.
- **The three-step check** and the append-only form of each edit: `shared/model-migration.md` § Migrating to Claude Fable 5.1 from Claude Fable 5 -> Breaking change 3, which this guide links to.
- **Extended thinking** (`https://platform.claude.com/docs/en/build-with-claude/thinking#preserved-for-model`): links to Preserved thinking -> Switch models and back.
- **Tool search** (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool`): `defer_loading` and search.
- **Mid-conversation system messages and tool changes** (`https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages`): `role: "system"` messages, `clear_at`, `tool_addition` / `tool_removal`, and defining a tool inside a message (beta `inline-tools-2026-09-15`).
- **Compaction and context editing** - the platform's server-side compaction and context-management docs (`https://platform.claude.com/docs/en/build-with-claude/compaction`, with its on-demand compaction and "Compaction and preserved thinking" pages): the shapes the check honours, including on-demand compaction (beta `compact-2026-09-04`).
- Per-platform availability of the opt-in controls: `shared/platform-availability.md`.
