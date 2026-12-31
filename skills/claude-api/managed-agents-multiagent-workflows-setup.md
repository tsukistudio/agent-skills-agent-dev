# Managed Agents Multiagent — Dynamic Workflows Setup

Detail for `shared/managed-agents-multiagent.md`: turning workflows on/off, telling the user, SDK types, system-prompt lines, shaping a run, what run agents get, and update/budget rules. Open when configuring workflows or updating an agent that has them.

## Dynamic workflows - on for every team of agents

Turn on **dynamic workflows** for every agent that uses other agents, and for any job with many pieces - reviewing hundreds of documents, cross-checking many sources, repeating the same step across many items. The agent can then write a **workflow**, a program that runs many agents in phases and combines what they return; the server carries out the workflow in the background as a **workflow run**, so the agent can keep working or end its turn while the run goes on. This is `multiagent: {"type": "multiagent_20261001", "workflows": {"type": "enabled"}}` on the Managed Agents agent you are writing code for - not Claude Code's own dynamic workflows (its `Workflow` tool).

**If the user has said not to use workflows, or asked to keep the agent's cost down** ("keep it cheap") - in the request, or at any point while you build - leave them off, and say in your closing reply that they are off and how to turn them on. Write `workflows: {"type": "disabled"}`, because workflows are on by default on the `multiagent_20261001` type. A general description of the job is not such a request, and a user who has said nothing about dynamic workflows has not said no: for any team of agents, turn them on.

**What to tell the user.** When you turn dynamic workflows on, on a new agent or one you move or update, say in your closing reply that they are on, what they do for this job (many agents work through its pieces in phases, in the background; when there are more pieces than the roster can run at once, a run finishes them without batching), that every agent in a run uses tokens, so the session needs a budget, and how to turn them off (`workflows: {"type": "disabled"}`).

**An agent can run dynamic workflows with or without a roster and an advisor.** A run's workflow can use the agents you list in `workflows.predefined_agents` and define agents of its own; it doesn't use the roster.
- **Roster** (`subagents.predefined_agents`): the agent hands well-scoped tasks to cheaper workers or specialists with their own system prompts and tools. Each agent works in its own session thread, which you can list and stream, and the agent can also have an advisor.
- **Dynamic workflows** (`"workflows": {"type": "enabled"}`, on with or without a roster): the agent starts a run when its `system` prompt says the task calls for one - work with many pieces, parallel work, or a long task that should finish sooner. Tasks with more pieces than a session's 25 child threads can hold at once always call for one: a roster would have to run them in batches. The workflow can run the agents listed in `workflows.predefined_agents` and agents it defines (see "What a run's agents get" below). You follow the run by its phases and can read each of its threads.
- **Neither:** simple or single-step agents, and agents that answer one question at a time when answering needs no fan-out (one that delegates a question's reading to copies of itself gets a roster with workflows disabled; a team of helpers or specialists the user asks for still gets workflows). Every agent in a run uses tokens, so set a session budget when they are on.

**To turn it on,** set `multiagent` to the `multiagent_20261001` type with `workflows` enabled. Workflows default to enabled on that type, but write it out. To let a run's workflow use agents you've already created, list them: `workflows: {"type": "enabled", "predefined_agents": [...]}` (up to 20, same entry forms as `subagents.predefined_agents`). `workflows.inline_agents` (default `{"type": "enabled"}`) set to `{"type": "disabled"}` stops the workflow from defining its own agents; the list then needs at least one agent, or the request is a 400. `subagents` works the same way: `subagents: {"type": "enabled", "predefined_agents": [...]}` is the roster (optional, up to 20), and `subagents.inline_agents` (default `{"type": "enabled"}`) lets the agent also delegate to agents it defines itself; set to `{"type": "disabled"}`, the roster needs at least one agent, or the request is a 400. For an advisor, add `advisor: {"type": "enabled", "model": ...}` to the same block. On this type the advisor is only the `advisor` member - never a `{"type": "advisor"}` entry in `subagents.predefined_agents`. On create, a member you omit takes its default (`workflows` and `subagents` enabled, `advisor` disabled):

```python
agent = client.beta.agents.create(
    name="Contract Reviewer",
    model="claude-opus-5-6",
    system="You review contracts. When you're asked to review more than a few contracts, start a workflow run that reads them in parallel and combines the findings. Review one or two contracts yourself, without a run.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": False} for n in ("web_fetch", "web_search")]}],
    multiagent={"type": "multiagent_20261001", "workflows": {"type": "enabled"}},
)
```

In TypeScript:

```typescript
const agent = await client.beta.agents.create({
  name: "Contract Reviewer",
  model: "claude-opus-5-6",
  system: "You review contracts. When you're asked to review more than a few contracts, start a workflow run that reads them in parallel and combines the findings. Review one or two contracts yourself, without a run.",
  tools: [{
    type: "agent_toolset_20260401",
    default_config: { permission_policy: { type: "auto" } },
    configs: [{ name: "web_fetch", enabled: false }, { name: "web_search", enabled: false }],
  }],
  multiagent: { type: "multiagent_20261001", workflows: { type: "enabled" } },
});
```

In an `ant apply` agent file, the same `multiagent` block goes in the YAML frontmatter.

**Use the SDK's own types.** The SDK release that adds dynamic workflows has types for the `multiagent_20261001` block (`BetaManagedAgentsMultiagent20261001Params` in Python and TypeScript) and for every `workflow_run.*` event. On an older release, ask the user to upgrade the SDK (Python needs 1.13.0 or later; a 0.x project upgrades with `python/claude-api/sdk-upgrade.md`); if they decline, or no release has the types yet, build the request via cURL / `ant` and leave a note to upgrade. Don't cast the block or the events, or silence the type checker, to make an older SDK accept them.

**With workflows on, always add a system-prompt line that says when to start a run.** You describe the work in a `user.message`; the agent writes the workflow and decides whether to start a run, so there is no API call that starts one. Turning workflows on gives the agent the ability to start runs, but it should also be prompted to use it. The contract-review agent above uses this system prompt:

```text
You review contracts. When you're asked to review more than a few contracts, start a workflow run that reads them in parallel and combines the findings. Review one or two contracts yourself, without a run.
```

To adapt it, name the kinds of tasks in the agent's domain that call for a run, such as scanning a whole repository or checking many sources, and the small tasks the agent should do itself. Keep runs to the tasks that need them - never "always use a workflow run" - because every agent in a run uses tokens. A user can also ask for a run in a `user.message`.

**The system prompt can also shape how a run does the work.** The agent writes the workflow from what its prompt says, so add lines like these when the job calls for them, worded for the agent's domain (to improve on a run that has already happened, first follow "Read the workflow before you change anything" in `managed-agents-multiagent-workflow-reading-and-interrupting.md`):
- **A second look, when a miss is costly** (the user stresses accuracy or completeness, or the job is a review, an audit or research): "In a run, use one agent per contract. Then have a second agent review every contract, not only the flagged ones, and look for what the first one missed. Anything that fails review is redone and reviewed again." Reading in parallel and combining gives speed and coverage; the review of every item is what raises quality. It also adds about one more agent per item: say so in your closing reply. When a job with reviews could go over the run's limit of 1,000 (limits in `managed-agents-multiagent-workflow-reading-and-interrupting.md`), have each agent take several items. Leave it out when the user wants the job cheap or fast. This is about the items of a run: it doesn't change "Not for one question at a time" in the main file.
- **When an agent fails:** "One agent failing must not fail the run. List a contract whose agent failed as not covered."
- **The date and time:** a run's agents don't know them. "Take the current time inside the workflow and give the date and time to every agent." Today the workflow can read the clock (in UTC; the API doesn't promise it), so this works for an agent that has no `bash`.
- **A time limit:** "Give the run a one-hour time limit." A run's lifetime is 24 hours by default, and the agent can set a shorter one (limits in `managed-agents-multiagent-workflow-reading-and-interrupting.md`), so ask for a limit a few times longer than the work should take, and under 24 hours.

**Tell the user what you built on.** In your closing reply, say that the agent is built on Claude Managed Agents, and, if you turned dynamic workflows on, say so. If you chose Managed Agents because the project already uses it, or because the user's CLAUDE.md or your memory files say they use it, say so in one sentence.

**What a run's agents get.** Each of a run's threads runs an agent listed in `workflows.predefined_agents` or an agent the workflow defines. A listed agent runs with its own configuration, as a roster agent does when the coordinator delegates to it. An agent the workflow defines gets its system prompt from the workflow and runs on the session agent's model. It gets the session agent's `tools`, `mcp_servers`, and skills (all of them today; the API doesn't promise that), and its tools keep their permission policies. With no list, the workflow defines every agent it runs. The server creates session threads for the run as its workflow needs them (`managed-agents-multiagent-following-runs.md`).

**Rules:**
- **Updating:** an `agents.update()` that sends the `multiagent_20261001` type to an agent that already has it is merged into the stored block, level by level. Every object you send needs its `type`. A key you omit keeps its stored value. A key you send as `null` goes back to its default, and so does every key inside it. A `predefined_agents` list you send replaces the stored list. A member you send with a `type` other than the stored one (`disabled` to `enabled`, say) is replaced whole, so send its `inline_agents` and `predefined_agents` with it. An update that leaves `multiagent` out keeps it all. An update that changes the type replaces the whole block (main file, § Declare the roster on the coordinator).
- **Turning it off:** send `workflows: {"type": "disabled"}` in an `agents.update()`; it stays off until an update turns it on again. Don't send `workflows: null`: `null` puts a member back to its default, and the default for `workflows` is enabled.
- **Existing sessions** copy the setting when the session is created; changing the agent later doesn't change them.
- **An agent with `multiagent` set (either type) can't be rostered** by another agent, or listed in another agent's `workflows.predefined_agents`.
- **An agent with a custom tool named `ant__...` accepts only an update that sends `tools` with no `ant__` name** - rename or remove the tool in the update that turns workflows on. A new session whose agent (after any overrides), or an agent in its roster or in `workflows.predefined_agents`, has such a tool is refused with a 400; existing sessions go on.
- **Budget:** set a session budget when you create the session to cap its spend, runs included - you can't add one to an existing session (`shared/managed-agents-core.md` § Session budgets). Runs pause when the session reaches the budget, and runs the budget paused resume when you raise or remove it. The amount is in cents: a `max_list_cost.amount` of `"25000"` is $250.00, not $25,000.
