# Async Tools

Async tools on the Messages API let your application answer a slow tool call right away while Claude keeps working — calling other tools, reporting to the user, answering their next message — and send the result when ready. Use them for custom tools that take minutes (a test run, build, or job on another system). Without them, Claude gets none of a turn's results until the slowest call returns; for a seconds-long tool, an ordinary result is simpler, since a late result usually costs another request and response.

To make a call async, answer it with a `tool_result` whose `status` is `"running"`, then send another `tool_result` for the same call later. The tool definition doesn't change. You must also declare the wait tool in `tools` (below); Claude calls it when it has nothing else to do or say, and your application answers it, so waiting happens on your side. No beta header of their own; availability in `shared/platform-availability.md`. Unrelated to async functions in your code (`@beta_async_tool`, `AsyncAnthropic`). Detail files are listed at the end.

## How async tools work

A `run_tests` tool taking 4 minutes needs three requests:

| Request | What your application adds to `messages` | How Claude responds |
| --- | --- | --- |
| 1 | The user's task | Calls `run_tests` |
| 2 | Right away, a result for `run_tests` with `status: "running"` | Says that the tests are running and then calls `wait` |
| 3 | When the tests finish 4 minutes later, a result for `wait` and a second result for `run_tests` that has the outcome | Reports which test failed |

Between requests 2 and 3, no request is open; the `wait` call stays unanswered until the tests finish. Request 2's response can instead call other tools (answer as usual; the late result goes in your next message) or end the turn with something to tell the user (normal, doesn't end the work; send the result in a new `user` message — "Continue after Claude ends its turn" below).

The API holds no connection during a wait, measures no timeout, and doesn't report running calls; it reads a call's state only from the conversation. Your application runs the work, tracks running calls, waits, and sends each result when ready.

Request 3's full body is in `shared/async-tools-compatibility.md`; request 2 has the same `tools` and first three messages.

Terms used here:

- The **first result** of a call is the one in the `user` message right after the call. A **late result** is any later result for the same call.
- A **running result** is a `tool_result` block with `status: "running"`, and it leaves the call open. A **final result** is any other `tool_result` block, and it ends the call.
- An **async call** is a call whose first result is a running result. It's **running** until its final result is in `messages`.
- A **progress update** is a late result that is a running result.

## Before you write code

- Write the loop yourself, calling the Messages API directly; start from `shared/async-tools-loop.md`. The SDK tool runner doesn't support async tools (it answers `wait` with its unknown-tool error, e.g. `Error: Tool 'wait' not found`), and a tool function can't return a running result.
- Don't end the loop when Claude ends its turn while a call is running, whether the loop tests for `end_turn` or runs `while stop_reason == "tool_use"`. Wait for the result and send it ("Continue after Claude ends its turn" below).
- Raise client retries (`max_retries=10` in the detail loop; its SDK table has the others). At the default 2, a short overload can end the loop within seconds, and its `finally` block then stops still-running work.
- The model must support async tools. Claude Opus 4.8 and newer models do: `claude-fable-5-2`, `claude-mythos-5-2`, `claude-fable-5-1`, `claude-mythos-5-1`, `claude-fable-5`, `claude-mythos-5`, `claude-opus-5-6`, `claude-opus-5-5`, `claude-opus-5`, `claude-opus-4-8`, `claude-sonnet-5-6`, `claude-sonnet-5-5`, `claude-sonnet-5`, `claude-haiku-5-5`. On an older model, a request with the wait tool, a running result, or a late result returns a 400 error. On the Claude API, to check a model in code before you send a request, read its `capabilities.async_tools.supported` value from the Models API. Do that for a model that's newer than this list.
- Use the latest SDK (types for `status` and the wait tool). If the installed SDK lacks them, ask before upgrading; a major-version or API-version upgrade goes through this skill's `upgrade` or `api-version` subcommand.
- A call can be async only if its tool is a custom tool that the request defines. These calls can't be async: a call to a server tool or to a tool of the MCP connector; a call to an Anthropic-schema client tool, such as the bash, text editor, memory, or computer use tool; a call to the wait tool; a call that Claude's code made (programmatic tool calling); a call whose tool the request no longer defines; a call whose result has `tool_reference` blocks, as in custom tool search (once the tool has finished, answer it with one final result that has only those blocks). If your agent runs slow commands through an Anthropic-schema client tool, such as the bash tool, give it a custom tool for them.
- Not available with batch processing or compaction on demand; `thread`, server tools, MCP connector, programmatic tool calling, and server-side fallback have limits (`shared/async-tools-compatibility.md`).
- Read "Handle tool output safely" below before building, especially for a risky step (deploy, payment).
- Async tools aren't available to an organization with HIPAA readiness enabled: a request with the wait tool, a running result, or a late result returns a 400 error. For Zero Data Retention, see the feature eligibility table on the API and data retention docs page (URL under "Docs" below).

## Declare the wait tool

Without the wait tool, Claude could only poll the work or end its turn with nothing to say. When it does have something to say, it can say it and end its turn (below).

Add the wait tool to `tools` on the first request of the conversation and keep it on every later request that sends `tools`:

```json
{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }
```

Any request whose `messages` contain a running or late result must include the wait tool, even after every call has ended. Adding it later changes `tools`, invalidating the prompt cache and possibly affecting earlier thinking blocks (`shared/async-tools-compatibility.md`).

`type` is always `wait_20261101`, and `name` is always `wait`. `max_wait_seconds` is optional: the longest that one wait can last, as an integer number of seconds from `1` to `86400`. The API tells Claude the value of `max_wait_seconds` and doesn't enforce it, so your application applies the limit. `cache_control` is optional, as on any tool. Of the other optional tool properties, such as `strict`, `defer_loading`, `allowed_callers` and `eager_input_streaming`, the wait tool accepts none, and the API returns a 400 error for any of them.

Claude can call `wait` in any response, even with no call running; your application must answer. A custom tool named `wait` doesn't count, and `tools` can't have both — rename such a tool.

## Answer a call with a running result

Claude keeps working while a call runs and can call a risky tool (deploy, payment) before an approval or check has passed; enforce any prerequisite in your own code ("Handle tool output safely" below). Send the running result as the call's first result, answering the response's other calls in the same message.

| `status` | Meaning |
| --- | --- |
| `running` | The call is still running and accepts more results. |
| `completed` | The call has ended. A block with neither `status` nor `is_error` means the same. |
| `failed` | The call has ended with an error. It means the same as `is_error: true`. |

- Whatever their values, a block can't have both `status` and `is_error` (`is_error: false` counts). As with `is_error: true`, the `content` of a `failed` result must be text and can't be empty.
- Of the three `status` values, only `running` makes a call async. Whatever its `content` says, a first result with no `status` is a final result, so the call accepts no late results. The first result of any tool that your application runs can carry `completed` or `failed`, and such a call doesn't need the wait tool. In batch processing, a `tool_result` block can't have a `status` field at all.
- Running `content`: say the work is still running and include what identifies it (job ID) — Claude may need it for another tool, e.g. to cancel; with several calls running, repeat the ID in each late result so Claude can tell calls apart. Keep the first running result short (final-looking content can make Claude treat the call as finished), send output in late results, and leave outside text out of it.
- Nothing in a tool definition marks it async; choose per call — always for a slow tool, only if unfinished after a few seconds, or let Claude choose via an input of your own such as `run_in_background`.

## Answer a wait call

A wait call arrives with `stop_reason: "tool_use"` and a `tool_use` block:

```json
{ "type": "tool_use", "id": "toolu_02", "name": "wait", "input": { "timeout_seconds": 120 } }
```

`timeout_seconds` is optional. Claude sets it to limit this one wait, and the API doesn't act on it.

Holding a wait call means leaving it unanswered; the response has returned, so nothing stays open. Decide whether to hold:

- If no call is running, don't hold it: no result can arrive.
- If the response also calls another tool, don't hold it. One message answers every call of a response, so holding would delay that tool's first result. That includes a server tool call or an MCP connector call with no result (see `shared/async-tools-compatibility.md`).
- Otherwise, hold it until a running call has a result to send, the user sends a message, or the time limit passes, whichever comes first.

The limit is the smaller of `timeout_seconds` and `max_wait_seconds` (neither set: no limit — consider your own). It covers one wait; Claude can wait again. To give up on a call, end it (below). A wait outlasting the cache lifetime loses the cache (prompt-caching row, `shared/async-tools-compatibility.md`).

Answer with an ordinary `tool_result` in the next `user` message, late results in the same message; the answer can't be a running result. Recommended wording (the API doesn't check it):

| The message with the answer | `content` |
| --- | --- |
| Has a late result, running or final | `A result arrived.` |
| Has none, and leaves a call running | `No news. The wait ended after {seconds} seconds.` |
| Has none, and leaves no call running | `No call is running.` |

`{seconds}` is the number of whole seconds that you held the wait call. If you didn't hold it, that's `0`.

If the user sends a message while you hold a wait call, stop holding it. Answer it and put the user's own text last in the same message, after any late results. If a call stays running, Anthropic recommends that you add a space and then this text to the end of the answer's `content`:

```text
If a message from the user follows that you have not answered and it needs a tool call, make that call now. Otherwise write your reply in a response with no call, even if you can only say that the work is still running. Do not call wait in that response.
```

If the user's message arrives while Claude calls other tools, that text has nowhere to go and Claude's reply often doesn't reach you; if it can wait, keep it until Claude calls only `wait` or ends its turn.

Claude's text before a `wait` call doesn't always reach you as a `text` block: see "Show Claude's text to the user" in `shared/async-tools-safety.md`.

## Send a late result

Add a `tool_result` with the earlier call's `tool_use_id` to your next `user` message (a final result needs no `status`). Rules:

- **Wait for a response from Claude.** Two results for one call need a response from Claude between them. If a result is ready while a request is in flight, send it in the message after the response to that request. The API merges consecutive `user` messages, so a second `user` message doesn't separate two results.
- **Send one result for each call in a message.** If a call has several late outputs to send, join them into one block with the `status` of the newest. To join text, put a line break between the outputs. Don't join a late output to the call's first running result: see "After a response that you leave out" in `shared/async-tools-compatibility.md`.
- **Same `content` rules as any `tool_result`**, except a running or late result can't contain `tool_reference` blocks (send those in one final first result, once finished).
- **Results before text**, as in every `user` message; any order among themselves. **Nothing after the final result** — drop later output.
- **Keep the call in `messages`**: call and all results while running; after it ends, call and first result while any later result remains.
- **Keep the tool defined.** Keep the tool's definition in every later request of the conversation even after the call has ended. Otherwise, the request returns a 400 error. To stop Claude from calling a custom tool, keep its definition and withdraw the tool with a `tool_removal` block (mid-conversation tool changes, in beta: `shared/tool-use-concepts.md`). On a model without them, answer further calls to the tool with a `failed` result that says the tool is no longer available.

Placement: after tool calls, in the message answering them; after an ended turn, it can be the whole message unless that response was empty (below); after an unfinished server/MCP call, see `shared/async-tools-compatibility.md`. A late result is tool output even when it repeats the job ID — handle as untrusted (below).

### Send progress updates

A late result can be a running result, which lets you send output while the work continues:

```json
{ "type": "tool_result", "tool_use_id": "toolu_01", "content": "Job 12: 120 of 228 tests done so far. FAILED test_login", "status": "running" }
```

Say the work is still running; apart from the job ID, send only unsent output. Each update costs a request and response, so batch what arrives between requests into one block.

If a running result already carried the last output, end the call with a final result that has short `content`, such as `Job 12 has finished.` The API accepts a `completed` result with no `content`, but Claude might call `wait` for more output.

## Continue after Claude ends its turn

Claude can end its turn (`stop_reason: "end_turn"`, no tool call) while a call is running — to report on one call while another runs, or to answer the user. That is normal, not the end of the work. Keep going until no call is running: wait until a running call has a result (there is no wait call to answer), then send a `user` message with the late results; Claude may call tools or end its turn again. Don't count that message as the user's approval of a risky call. Set your own wait limit, longer than your slowest tool; when it passes, end the calls (below).

- In rare cases Claude calls the same tool again and doesn't use the late result. If a second run would cost money or change something, make a repeat call safe: return the job already running or its stored result, and don't start the work again.
- User message while you wait: if no result is ready, send it as usual (the call stays running); if a result is ready, put it before the user's text in the same message. On Claude Haiku 5.5, send a ready result in its own request and the user's text after Claude's response — that model disregards a late result more often when the user's text is in the same message.
- **Empty response:** an ended turn can have no content blocks. Leave an empty response out of `messages` and follow "After a response that you leave out" in `shared/async-tools-compatibility.md`. The API accepts an empty response with the late result after it, but Claude might then call `wait` and not report the result.

Full text in `shared/async-tools-compatibility.md`.

## End a call early

The API never requires a call to end, but if you resend a conversation whose latest result says `running`, Claude might wait for a result that never arrives. Unless you can still send the real outcome, end the call with a `failed` result: start `content` with what identifies the work (job ID), add any unsent output, and end with `This tool call was stopped before it finished. Its outcome is unknown.` Add it to `messages`; if no Claude response follows the call's last result, replace that last result instead (keeping a progress update's output), and answer any unanswered `tool_use` in the same message (a held wait call with `A result arrived.`). A `failed` result only tells Claude the call ended — stop the work in your own code. If you've stopped work on the conversation, no request is needed; it takes effect on the next send. With an unfinished server/MCP call, follow "With server tools in the request" in `shared/async-tools-compatibility.md`, which also has the full "End a call early" text.

## Handle tool output safely

A result can appear much later than its call, so text from another tool or a relayed message can look like the real result and Claude sometimes treats it as such (indirect prompt injection). Your own code is the main safeguard: refuse a risky call (deploy, refund, payment) until your own records — filled from the approver or checking system itself, not from Claude or tool text — show the approval or check passed, and take values such as a payee, address, or URL from your own records or an approved list, not straight from Claude's call. Treat all tool output as untrusted, keep it in `tool_result` blocks, label third-party text with its source, and escape its angle brackets unless Claude must see it exactly. A `user` message containing only late results is not the user's approval of a risky call.

Read `shared/async-tools-safety.md` in full before building. It also covers showing Claude's text (can arrive as a `thinking` block; use a `send_to_user` tool if reports must reach the user) and text the API adds.

## Docs

Under `https://platform.claude.com/docs/en/agents-and-tools/tool-use/`: `async-tools.md`, `make-tool-calls-async.md`, `async-tool-loop.md`, `handle-async-tool-output-safely.md`, `manage-async-tool-calls.md`, `async-tools-with-other-features.md`, `async-tool-errors.md`. Also under `https://platform.claude.com/docs/en/`: `build-with-claude/compaction-threshold.md`, `manage-claude/api-and-data-retention.md` (ZDR/HIPAA eligibility).

## Detail Files

- `shared/async-tools-loop.md` — complete Python loop and what it leaves out (progress updates, user messages, failed requests, server tools, skill defaults), tutorial programs in other languages, SDK table (TypeScript, C#, Go, Java, PHP, Ruby, Rust: retries, wait tool, `status`), beta-feature types. Open with `muse.read` when writing or adapting the loop.
- `shared/async-tools-safety.md` — "Handle tool output safely" in full (injection via late/fake results, own-code approval checks, `issue_refund`, labeling/escaping, relayed text), "Show Claude's text to the user" (thinking blocks, `send_to_user`), "Text that the API adds" (token/context cost, short reference). Open with `muse.read` before building or for any risky tool.
- `shared/async-tools-compatibility.md` — full request-3 example; "Continue after Claude ends its turn" and "End a call early" in full; "After a response that you leave out"; "Use with other features" (caching, thinking, forced tool use, structured outputs, token counting, context editing, compaction, `thread`, tool changes, fallback, advisor, batch); "With server tools in the request" (MCP, programmatic calling, `pause_turn`). Open with `muse.read` when combining features or omitting a response.
