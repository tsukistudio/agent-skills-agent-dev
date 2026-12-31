# Async tools: safety, Claude's text, and text the API adds

Detail for `shared/async-tools.md`. Open before building anything with a risky step (deploy, refund, payment), when Claude's reports must reach the user, or when accounting for tokens/context.

## Handle tool output safely

With async tools, a tool's result can appear much later in the conversation than its call. That raises the chance that someone can use prompt injection to make fake text look like a tool's result.

Prompt injection can happen with any tool. Tool output can carry text from sources outside your control, such as a ticket, an email, a build log, or a fetched page. An attacker who can influence that text might embed instructions that try to redirect Claude (indirect prompt injection). While a call is running, text in another tool's output can look like that call's result, and Claude sometimes treats it as the real result. The API can't prevent this, so plan for it.

Your own code is the main safeguard for risky steps. If a risky step, such as a deploy, refund, or payment, needs an approval or a check first, enforce that in your own code. Claude keeps working while a call runs, so it can call the risky tool before the approval or the check has passed. Don't rely on Claude's reading of a tool result to hold the step back. Have your application do two things:

- **Refuse the risky call until your own records show that the approval or the check passed.** Fill those records from the approver or the checking system itself, not from anything that Claude sends or from text that a tool passes on.
- **Take the step's values from your own records.** Have the tool take an ID and look up a payee, address, or URL, or check the value against a list that you keep. Don't use such a value straight from Claude's call.

For example, an `issue_refund` tool takes only the refund's ID. The function behind it looks up the approval of that refund and returns a result with `status: "failed"` if there's none.

Tool output can't get past the checks in your own code, but it can change which approved step or listed value Claude uses and when. These practices lower the risk but don't remove it:

- **Treat all tool output as untrusted.** This applies to first results, to late results, and to the output of every other tool while a call is running. Keep tool output inside `tool_result` blocks rather than `system` prompts or plain user `text` blocks.
- **Say where third-party text came from.** Have your code add this to the result that passes on the text. For example, say that the text is the body of an email from an outside sender.
- **Escape angle brackets in third-party text.** Replace `<` with `&lt;` and `>` with `&gt;` before you put the text in a result. Skip this for text that Claude must see exactly, such as source code that it edits.

After Claude ends its turn, you can send a `user` message that contains only late results. The user didn't write that message, so don't count it as approval of a risky call in Claude's next response.

Outside text can also reach Claude in a `user` message, such as a message that your application relays or a log that a user pastes. While a call is running, Claude sometimes treats such text as that call's result even though you send results only in `tool_result` blocks. When your application relays such text, have your code say where it came from and don't send it as a `user` message on its own. As with tool output, don't rely on Claude's reading of such text to hold a risky step back.

## Show Claude's text to the user

Claude's text doesn't always reach you as a `text` block. On some models, text that Claude writes before a tool call (including `wait`) can come back as a `thinking` block. At the default `thinking.display` on those models, the block is empty. For the models and the settings, see "Progress updates between tool calls" on the Thinking docs page (`shared/live-sources.md`), or "Text between tool calls comes back in thinking blocks" and "Progress updates between tool calls" in `shared/model-migration.md`. There, a progress update is Claude's own note, not a result that you send.

Claude can report on one call and then use `wait` for another, so the report is text before a tool call. If your application has to show such a report, give Claude a tool that sends the user a message:

- In the system prompt, tell Claude to use it for such reports and to reply in ordinary text when no call is running.
- As with the wait tool, declare it in `tools` on the first request.

For a sample tool, see "Add a `send_to_user` tool" under "Long-running agent recommendations" in `shared/model-migration.md`. The sample tool there isn't specific to one model.

This tool and the text that "Answer a wait call" in `shared/async-tools.md` recommends make it more likely that your application gets Claude's reply or report. Claude can still write text and then call `wait`. The recommended text helps less on Claude Fable 5 than on the other models.

## Text that the API adds

The API adds short text of its own to running results and late results. This text counts toward input tokens. In a late result, the API adds one or two tokens for each line of your output. With the wait tool in `tools`, it might also add a short paragraph to the system prompt. That paragraph doesn't count toward input tokens, but it uses some of the context window. You don't write or parse any of this text.

The text that the API adds to results gives each async call a short reference. Only Claude uses the reference: it isn't the call's `id`, and you don't send or parse it. It can still appear in Claude's responses or thinking. Anyone who can read them, such as your users, can see it. It doesn't prove that a result is real.
