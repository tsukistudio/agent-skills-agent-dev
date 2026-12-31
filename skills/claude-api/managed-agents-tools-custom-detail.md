# Managed Agents Tools - Custom Tool Client Detail

Detail for `shared/managed-agents-tools.md` § Custom Tools. Open this when writing or reviewing the client loop: approvals that close mid-flight, reconnecting to a paused session, and the SDK session tool runner's limits.

## Approvals, reconnects, and updates

- **After an approval**, send the `user.tool_confirmation`, then run the tool and send its `user.custom_tool_result`. A client that does only this still runs a call that an interrupt closed while someone was approving it. For a client that real users depend on, run the tool only once the server echoes your `allow` on the stream, as the reference loop does: a closed call's confirmation still returns 200, but gets no echo. The echo can wait for the turn's earlier calls, so answer those without waiting for it. In `events.list()`, count a confirmation only if it has a `processed_at`. Skip any call that closed before you ran it: a result that you didn't send, or the end of its thread, shows that.
- **When you reconnect to a paused session**, `stop_reason.event_ids` on the latest `session.status_idle` lists the calls to answer. A call you already approved still shows `ask`, so check the session's events for your confirmation and send only its result. Skip a call if its thread has terminated or already shows a result that you didn't send. With async tools, the latest idle might not list a waiting call (`shared/managed-agents-async-tools.md`).
- **SDK runners.** Before you set `auto` or `always_ask` on a tool that the SDKs' session tool runner or environment worker serves, move to the latest SDK: an older one can run every call, even a denied one. The latest holds an `ask` until your code sends its `user.tool_confirmation`. The new fields' types need that release too.
- **Updates replace `tools`.** An update that sends a custom tool without its `permission_policy` silently resets it to the default, so send it again. To tell whether an agent needs an update, compare only the fields that you set: a read can hold fields and defaults that you never sent.

## SDK session tool runner

**In Python, TypeScript and Go, the SDK's session tool runner can run the calls for you** (`{lang}/managed-agents/README.md`). It skips denied and closed calls, serves subagents, reconnects and retries its sends.

- Your own event loop still allows or denies each `ask`, which `auto` can return too.
- Give it every custom tool that this client answers. On a cloud environment, never give it the agent toolset: the sandbox's commands would also run on your machine.
- A call gets 325 seconds (Go's `ToolTimeout` changes that). Calls run one at a time, so with async tools or subagents raise `max_concurrent_calls` if your tools can overlap.
- It acts on a call's first confirmation, whoever sent it, so keep API credentials out of the agent's reach, or it can approve its own call (`shared/managed-agents-async-tools.md` -> Scripts can answer calls too). A tool that was running when the process died runs again, so make your tools safe to repeat.

For a client that real users depend on, use the runner if no call needs approval. With approvals (`auto` or `always_ask`), for longer calls, or in another language, start from "Reference: Custom Tool Loop" in `python/managed-agents/README.md` or `typescript/managed-agents/README.md`. For a session that starts workflow runs, use `shared/managed-agents-multiagent.md` -> "A loop that follows runs".
