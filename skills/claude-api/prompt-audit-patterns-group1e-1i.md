# Prompt Audit Patterns - Group 1e-1i: Prohibitions, Output Shaping, Ownership, and Per-Model Lines

Open this file with `muse.read` before the Step 4 scan in `shared/prompt-audit.md`, in order with the other pattern files. Each row gives the pattern, why it is cruft, and the fix; the Signals lines are greppable starting points, not findings. Paths in this guide named `shared/...` are from the skill root; this detail file sits beside the skill's `SKILL.md`, and the main guide is `shared/prompt-audit.md`. Step and group numbers below are that guide's.

### Group 1 - Dated prompt text (continued)

#### 1e. Prohibition clusters - judge by provenance, not by whether the model "needs it"

A run of unconditional "never / don't / must not" lines is audited by asking, for each, **does it carry a stated reason or encode a real business/policy constraint?** - not "does the target model still need this guardrail?" (the latter question keeps everything, because nothing is *harmful* to say). Prohibitions that encode observable constraints (refund caps, data rules, compliance language, promises the business must not make) stay, ideally with their reason beside them. Prohibitions that merely describe an undesirable *output style* with no provenance - banned phrases, tic lists, "don't start with 'Certainly'" written against an older model's habits - are cruft: restate the desired style positively in one line, or attach the real reason if there is one. A surrounding cluster of legitimate reasoned prohibitions does not launder the no-provenance ones mixed into it; classify each line separately.

**One exception to "restate positively": frontend design direction on Claude Opus 5.5.** Asked for frontend work without direction, it falls back on a few default styles, and a general "avoid a generic AI look" mostly swaps one default for another - that vague line is the finding. A list that names the specific defaults to avoid (a cream background, italic accent words in headlines, numbered "01/02/03" section labels, monospace labels, pill-shaped buttons) is the form that works: keep it, and extend it from the styles the first result used instead. Propose rewriting the vague line into named patterns, never deleting the list. Keep such a list on Claude Opus 5.6 too.

#### 1f. Output-shaping choreography - one pattern, remove every limb

Fixed interim-update cadences ("after every third tool call, post a progress note"), numeric output ceilings ("under 120 words", "at most five bullets"), and cut-the-detail instructions are manifestations of the **same** over-constraint pattern, written for models that padded or rambled. They are removed *together*: a stated operational reason ("queue throughput", "supervisors skim") does not convert a numeric clamp into a keeper - re-express the goal as audience/outcome framing without the number ("replies are scan-able and answer only what was asked"), and keep any genuinely format-sensitive requirement as a format instruction, not a word count. Removing the cadence while keeping the ceilings leaves the pattern in place. The exceptions are the text keep-list item 11 protects and, on any target, a strict limit as 1h defines it.

#### 1g. Who owns the code - targeting Claude Fable 5.2 or Claude Mythos 5.2

Run this only on a prompt for an agent that edits code. These models act on what the prompt says about who owns the code. With nothing said, or with the code framed as someone else's, they tend to add to the existing structure, even repeating code. A line saying the code is the model's own often leads it to restructure as it works, and to make changes nobody asked for. So compare what the prompt and every file that loads with it say against what is wanted for the code the agent edits. That code may not be this repository. The sentence to add, called the ownership sentence here, and its measured costs are in `shared/model-migration.md` -> Migrating to Claude Fable 5.2 -> Behavioral shifts -> Say who owns the code: take them from there, not from memory.

The first row that fits applies.

| The prompt | What is wanted for the code the agent edits | Finding |
|---|---|---|
| Has the ownership sentence, or a line like it | The user owns the code and wants it changed as little as possible, and something besides a scope rule shows this | `remove` the line |
| Has the ownership sentence, or a line like it, and a rule limiting scope, such as "no drive-by refactors" | Anything else | `flag` both, quoted, as a conflict whose fix would weaken a prohibition: the model can still restructure with the rule in place, and keep-list item 11 keeps the sentence unless the row above fits. Say that the user decides which goes, by whether the structure should improve |
| Says nothing on ownership, or frames the code as someone else's | Instructions or notes show the agent adding repeated code where a restructure was wanted | `add` the ownership sentence, or `rewrite` the framing as that sentence, and give its cost in the finding. If a rule limiting scope is there too, `flag` the rule and the notes instead, as the same kind of conflict. Where the code really is someone else's, as in a customer's repository, leave it either way |
| Anything else | | Not a finding: leave it |

**Signals:** `(code|code ?base|repo\w*|project) is (yours|your own)|you own|owner (and|of)|maintainer of|someone else.s|(user|customer|client)s?.?s? (code|repo|project)|drive-by|(minimal|small|smallest)( possible)? (diff|change|edit)|(changes?|diffs?) (small|minimal)|only (change|touch) what|refactor`; in instructions and notes, `duplicat|repeated code|copy-paste`.

#### 1h. Lines that fit differently - targeting Claude Opus 5.6

Run this on an application's own prompts, not on Claude Code's configuration files. Where a row here and a row in 1a-1g match the same text, this one applies. Each named line is in `shared/model-migration.md` -> Migrating to Claude Opus 5.6 -> Behavioral shifts: take it from there, not from memory, with any cost it names.

| The prompt has | What Claude Opus 5.6 does | Finding |
|---|---|---|
| A word or character limit that is strict: code rejects or cuts a longer reply, or the destination can't hold one (an SMS, a form field). A preference for short replies is 1f | It can go slightly over a limit | Keep the limit and any check in code, and `add` the Word limits line. Say that a reply can still go over, to include safety information |
| A request for only a number that takes a calculation, at `low` or `medium` (the default) effort | It occasionally skips steps and miscalculates | `rewrite` a "think step by step" line there as the Quick calculations line. With no such line, `add` it where code or a person relies on the number. Where code already holds the inputs, do the arithmetic in code instead (1b) |
| A push to read more ("read every document in full", "search exhaustively"), in work other than coding | With search or document tools, it can read more than the task needs without being pushed | `remove` it (medium confidence), unless the task needs full coverage. `add` the Research line only where the repository shows too much reading |
| The Research line, in a coding agent's prompt | The line isn't recommended for coding | `remove` it |
| A brevity line ("be concise", "key points only") on work that has to be complete, such as legal review | It writes more concisely than Claude Opus 5.5, in rare cases too tersely | `remove` it (medium confidence). `add` the Concise writing line only where the repository shows points left out |
| A request to tell the user the plan before starting | In agentic coding, it can start calling tools before it states a plan | Not a finding: this is output for the user, not 1b's "plan before acting" |
| No such request, in a coding agent that a person watches | The same | `add` the Sharing progress line where the repository shows that users want the plan first |
| An agent's prompt, where the repository shows needless stops: it pauses over minor side effects, or leaves work unfinished over another agent's warning or a note | It can be more cautious than the task needs | `add` the Check-ins line (in a sub-agent or a run with nobody to answer, with the sentence that follows it there), and keep one that is already there. Keep every approval rule and permission check (Group 2 audits those). Where the prompt says on purpose to obey other agents' warnings, or a safety check sends them, `flag` the conflict instead |
| A request for bulleted messages that hold quotes or code blocks, most of all through a tool | It can leave the block unindented, which splits the list | `add` the Lists line where the repository shows split lists |
| A request for visual work: an artifact, web page, 3D scene, video or game | It polishes visuals more when asked, at a higher cost | `add` the first Visual quality line to the `user` message where the repository shows that users want more polish, and the second only for a long build where quality matters more than time. Either line, already in such a request, is not a finding |
| A request for a timeline or an estimate of people's work that doesn't say who does it | Its estimates usually assume that it does the work | `add` a sentence saying that people will. An estimate of its own work needs no prompt change |

**Signals:** `[0-9]+ (words|char)`, with a length check or a slice on the reply in code; `(only|just) (the|a) (number|total|figure)|number only`; `exhaustive|(read|search) (every|all)|in full`; `Keep each tool output small`; `concise|brief|key points`; `timeline|estimate|\bETA\b`; in notes, issues and transcripts, `check(s|ing)?.in|stop(s|ped)|unfinished|plan first|indent|bullet|polish|ugly|bland`.

#### 1i. Blanket writing-style rules - targeting Claude Opus 5.6 or Claude Opus 5.5

Run this on instruction files (`CLAUDE.md`, user-level ones, memory files and output styles included) and on a general-purpose agent's system prompt. A style rule with no scope reaches everything the model writes: replies, progress updates, docs and the text in what it builds. These rows apply even though the rule is the author's own preference, and ahead of any row in 1a-1h. Report them at medium confidence, saying what the rule costs so that the author can decide. Change only the rule: the file's facts, commands and conventions stay.

| The rule | What it does | Finding |
|---|---|---|
| Gives up grammar for brevity: "sacrifice grammar for concision", "drop articles", "fragments are fine", "talk like a caveman" | Claude Opus 5.6 follows it literally, and its replies become clipped and much harder to read. Claude Opus 5.5 mostly keeps its grammar, so the rule may have seemed harmless | `remove` all of it, without putting "be concise" in its place |
| Names a controlled language for all writing, such as ASD-STE100 (Simplified Technical English) | The writing gets stiffer and less natural | `remove` it. Where a deliverable has to meet the standard, such as a maintenance manual, `rewrite` the rule to cover only that deliverable |
| A bare "be concise", "be brief" or "be extremely concise" | Claude Opus 5.6 is already concise, so the rule adds little, and it can make progress updates read worse | `remove` it. On Claude Opus 5.5, or where it was added for Claude Opus 5's verbosity (1d), `flag` it as a removal to test |
| Asks for simple or short writing because of the reader's own needs, such as ADHD, dyslexia or a second language | It can help replies to that reader, but it can spread into docs and product text meant for other people | `rewrite` it, keeping the author's words and adding a scope: "This is for your replies to me. Write docs and product text for their own readers." Never remove the need |

A rule that is already limited to one kind of text (commit messages, a manual, replies to the author) is not a finding here, unless it gives up grammar in replies or progress updates and isn't there for the reader's own needs.

**Signals:** `grammar|fragments|telegraphic|caveman|drop (the )?articles`; `STE-? ?100|simplified (technical )?english|controlled (english|language)`; `concis|brief|terse`; `ADHD|dyslexi|simpl(e|y)|plain (english|language|words)`.
