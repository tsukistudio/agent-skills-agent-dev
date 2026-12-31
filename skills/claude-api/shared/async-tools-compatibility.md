# Async tools: compatibility, request example, continuing and ending

Detail for `shared/async-tools.md`. Open when a response is left out of `messages`, when combining async tools with another feature, when server tools, the MCP connector, or programmatic tool calling are in the request, or for the full request example and the full continue/end-early text.

## Request example, continuing, and ending a call

This is the body of request 3. Request 2 has the same `tools` and the first three messages:

```json
{
  "model": "claude-opus-5-6",
  "max_tokens": 16000,
  "tools": [
    {
      "name": "run_tests",
      "description": "Run the test suite of one package. A run takes minutes.",
      "input_schema": { "type": "object", "properties": { "package": { "type": "string" } }, "required": ["package"] }
    },
    { "type": "wait_20261101", "name": "wait" }
  ],
  "messages": [
    { "role": "user", "content": "Run the tests of the api package and tell me what failed." },
    { "role": "assistant", "content": [
      { "type": "tool_use", "id": "toolu_01", "name": "run_tests", "input": { "package": "api" } }
    ] },
    { "role": "user", "content": [
      { "type": "tool_result", "tool_use_id": "toolu_01", "content": "Started job 12. The tests are still running.", "status": "running" }
    ] },
    { "role": "assistant", "content": [
      { "type": "text", "text": "The tests are running." },
      { "type": "tool_use", "id": "toolu_02", "name": "wait", "input": {} }
    ] },
    { "role": "user", "content": [
      { "type": "tool_result", "tool_use_id": "toolu_02", "content": "A result arrived." },
      { "type": "tool_result", "tool_use_id": "toolu_01", "content": "227 passed, 1 failed: test_login" }
    ] }
  ]
}
```

## Continue after Claude ends its turn

Claude can end its turn while a call is running. For example, it can do so to report on one call while another runs or to answer the user. Ending its turn is a normal part of the conversation, not the end of the work. The response has a `stop_reason` of `end_turn` and no tool call. A loop that stops there never sends the call's result, so keep going until no call is running:

1. Wait until one of the running calls has a result to send. There's no wait call to answer here.
2. Send a `user` message with the late results. Claude's response can call tools or end the turn again. Don't count that message as the user's approval of a risky call.

Set your own limit on how long to wait. Make it longer than your slowest tool takes. When it passes, end the calls ("End a call early" below).

In rare cases, Claude calls the same tool again and doesn't use the late result. If a second run would cost money or change something, make a repeat call safe. For example, return the job that's already running or its stored result, and don't start the work again.

If the user sends a message while you wait, what you send depends on the results:

- If no result is ready, send the user's message as usual. The call stays running.
- If a result is ready, put it before the user's text in the same message.

On Claude Haiku 5.5, send a ready result in a request of its own, and send the user's text after Claude's response. This model disregards a late result more often when the user's text is in the same message.

### If the response is empty

The response that ended the turn can be empty: its `content` has no blocks. A loop that stores every response needs a check for this. Leave an empty response out of `messages`. When a result is ready, follow "After a response that you leave out" below.

The API accepts an empty response in `messages` with the late result after it, but Claude might then call `wait` and not report the result.

## End a call early

Your application can stop work on a conversation while a call is running. For example, it might stop when the user cancels or the process shuts down. The API never requires a call to end. But if you send the conversation again later, the call's latest result still says `running`, and Claude might wait for a result that never arrives.

Unless you can still send the call's real outcome, end the call:

1. Write a `failed` result. Start its `content` with what identifies the work, such as the job ID. Then, add any output that you haven't sent. End with `This tool call was stopped before it finished. Its outcome is unknown.`
2. Add the result to `messages`. If no response from Claude follows the call's last result in `messages`, replace the last result ("After a response that you leave out" below) instead of adding a second one. If that result is a progress update, keep its output in the new result, or it's lost.
3. If the last response in `messages` has a `tool_use` block with no result, such as a held wait call, answer it in the same message. As "Answer a wait call" in `shared/async-tools.md` recommends, answer a wait call with `A result arrived.`

A `failed` result only tells Claude that the call has ended. It doesn't stop the work itself, so stop that in your own code.

If you've stopped work on the conversation, you don't need to send a request for this. The result takes effect the next time you send the conversation. To end one call while the conversation continues, send the result in your next request. If the last response has a server tool call or an MCP connector call with no result, follow "With server tools in the request" below.

## Rules and special cases

### After a response that you leave out

You might leave a response out of `messages`. For example, the response is empty, or `max_tokens` cut it off in the middle of a tool call. The `user` message that you sent last is then still the end of `messages`, so a new result goes in that same message. A message can contain only one result for each call. So what you do with a call's new result depends on what the message contains for that call:

| In the message | New result | What to do |
| --- | --- | --- |
| Nothing for the call | Running or final | Add the new result to the message. |
| The call's first running result | Final | Replace the block with the new result alone. Keep what identifies the work, such as the job ID, in the new result. |
| The call's first running result | Running | Leave the block as it is and don't send the new output yet. |
| A progress update | Running or final | Replace the block with one that has the output of both and the `status` of the new result. Otherwise, the update's output is lost. |

The two kinds of block differ for these reasons:

- **A first running result:** Output doesn't belong in a first running result. For a final result, the API accepts one block with the text of both. But in this block, text that says that the work is still running can lead Claude to call `wait` and not report the outcome.
- **A progress update:** Words such as "so far" can stay in the block because the API tells Claude a late result's `status`.

If the message has the call's first running result and the new result is also running, keep waiting and send the new output in the call's final result. To send it sooner, send the request again and send the output as a late result after Claude's response.

Leave the message's other blocks as they are. Even beside a new result, a wait call's answer stays too: it says how that wait ended.

For example, Claude answers the first running result of job 12 with an empty response, and then the job finishes. The last message becomes:

```json
{
  "role": "user",
  "content": [
    { "type": "tool_result", "tool_use_id": "toolu_01", "content": "Job 12: 227 passed, 1 failed: test_login" }
  ]
}
```

If your requests send `thread`, see that field's row under "Use with other features" below before you change an earlier message.

### Use with other features

| Feature | With async tools |
| --- | --- |
| Prompt caching | Supported. A late result goes at the end of `messages`, so it usually changes nothing that is already cached. After an empty response or a response that you leave out, a late result can invalidate the cache from the previous result on. A late result right after a response that ends at a `compaction` block can invalidate the cache from the call's latest result before the block on. Adding the wait tool changes `tools`, which invalidates the cache. Tool result clearing: An async call's results can keep the prompt over an `input_tokens` trigger (the default). Each new ordinary result can then make `clear_tool_uses_20250919` clear an older one, which invalidates the cache each time. Set `clear_at_least` to clear in larger batches. A long wait: A wait that outlasts the cache's lifetime loses the cache. To keep the cache during a long wait, send the previous request again with `max_tokens: 0` before the cache expires. The previous request is the one that Claude answered with the wait call. `shared/prompt-caching.md` lists the requests that can't use `max_tokens: 0`. |
| Thinking blocks in earlier responses | Supported. Before you add or edit the wait tool entry in a conversation that has started, or edit or drop an earlier call or result, read the paragraphs on async tools in `shared/tool-use-concepts.md`, "Tool Runner vs Manual Loop". |
| Forcing tool use | Supported where the model and the thinking setting allow forced tool use (`shared/tool-use-concepts.md`, "Tool Choice Options"). The wait tool counts as one of the request's tools, so a `tool_choice` of `any` can pick it, and one of `tool` can name it. |
| Structured outputs | Supported. Claude can end its turn while a call is running, so a JSON response isn't always the final answer. Give your schema a field that says whether the work has finished, or check your own running calls before you treat the response as final. |
| Token counting | Supported, by the same rules as a Messages request. A count includes the wait tool, the text that the API adds to results, and any call that Claude still receives after a compaction summary. |
| Context editing | Supported. `clear_tool_uses_20250919` leaves every async call and all its results in place even after the call has ended. That affects the cache: see the row on prompt caching. |
| Compaction on demand | Not available. With a running result or a late result in `messages`, a request that sets `compaction` returns a 400 error, even after every call has ended. |
| Compaction at a token threshold | Supported. The `compact_20260112` edit isn't the `compaction` parameter. Normally, you can drop the messages that come before a `compaction` block. If no summary is generated, the block's `content` is `null` and the API ignores the block. Nothing is compacted, so keep the original messages. With async tools, a call is still running at the block if its latest result before the block has `status: "running"`. If a call was still running at the block, keep the messages even after the call ends. The call then accepts its later results as usual with or without a summary in the block. Without those messages, a request with a later result of the call returns a 400 error. If a later `compaction` block has a summary and no call was running at it, you can drop all the messages before that later block. That also undoes any `tool_addition` or `tool_removal` block among them. If your requests send `thread`, see the next row. |
| The `thread` field | Supported with limits. Before you send it, read "Async tools on a thread" in the file that `SKILL.md`'s reading guide names for that field. |
| Mid-conversation tool changes | Supported. A custom tool that a `tool_addition` block defines can have async calls. A call still accepts late results after a `tool_removal` block withdraws its tool. In a request with a running result or a late result, the wait tool must be available after the last message. Otherwise, the request returns a 400 error. |
| Server-side fallback | Supported with limits. These rules apply to a request with the wait tool, a running result, or a late result. Each model that you list in `fallbacks` must support async tools, or the request returns a 400 error. With `fallbacks: "default"`, the API skips fallback models that don't support them. If that leaves no fallback model for the refusal's category, the refusal stands. A model that you fall back to on the client side must support them too. |
| Server tools, the MCP connector, and programmatic tool calling | Supported with limits. Their calls can't be async. For what to send beside them, see "With server tools in the request" below. |
| Advisor tool | Supported. The advisor's `model` must support async tools if the request has the wait tool, a running result, or a late result. Otherwise, the request returns a 400 error. |
| Batch processing | Not available. In a batch, a request with the wait tool or `status` ends with an `errored` result. |

### With server tools in the request

A response can have a `server_tool_use` or `mcp_tool_use` block with no result: no later block in the response has its `id` as `tool_use_id`. The API runs that call when you send the next request. What you send depends on the response's `stop_reason`:

- **`pause_turn`:** Send the response back with no `user` message after it. Send a late result after the next response that isn't paused. The API accepts one with the paused response, but Claude might treat it as text in the other tool's output, tell the user, and wait.
- **`tool_use`:** As usual, answer the response's `tool_use` blocks in one `user` message. A first result can be a running result, and late results of earlier calls can go in the same message. Don't hold a wait call. That would delay the server tool call or MCP connector call.
- **Another value, such as `max_tokens`:** Leave the response out of `messages`. See "After a response that you leave out" above.

With programmatic tool calling, a `tool_use` block whose `caller` field names code execution is a call that Claude's code made. It can't be async, so answer it with a final result. The code waits about 4 minutes for that result. If the work takes longer, send a final result within that time that says the work continues, and let Claude get the output from a later tool call. A late result of another call can go in the same message. To avoid such calls to a slow tool, set the tool's `allowed_callers` field to `["direct"]` or leave the field out. Claude then calls the tool directly, and a direct call can be async.

While a server tool call, an MCP connector call, or a run of Claude's code is unfinished, the `user` message can contain only `tool_result` blocks. Keep the user's text until a response leaves none of them unfinished.
