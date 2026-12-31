# Managed Agents Multiagent — Roster Examples

Detail for `shared/managed-agents-multiagent.md`: worked Step 1–3 roster examples and a full roster declaration. Open when writing coordinator/worker/specialist agent code.

**Step 1 - the smallest useful roster is the agent itself.** Add a `multiagent` block whose only roster entry is `{"type": "self"}`. The coordinator can then hand self-contained sub-tasks to copies of itself - same model, system prompt, and tools, minus the ability to delegate further - and combine what they report. Workflows stay on, so its `system` prompt also says when to start a workflow run (§ Dynamic workflows).

```python
agent = client.beta.agents.create(
    name="Research assistant",
    description="Researches a question end to end. A copy can be spawned to own one well-scoped sub-question.",
    model="claude-opus-5-6",
    system="You are a research assistant. When a request splits into independent sub-questions, delegate each to a copy of yourself, one self-contained task per copy, then verify and combine their reports. When a request needs dozens of sources read, start a workflow run that reads them in parallel and combines the findings.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": True} for n in ("web_fetch", "web_search")]}],  # research needs the web
    multiagent={"type": "multiagent_20261001",
                "subagents": {"type": "enabled", "predefined_agents": [{"type": "self"}]},
                "workflows": {"type": "enabled"}},
)

session = client.beta.sessions.create(
    agent=agent.id, environment_id=env.id, async_tools={"type": "enabled"},
    budget={"type": "limit", "max_list_cost": {"amount": "2500", "currency": "USD"}},  # $25.00 cap, runs included
)
```

**Step 2 - move the reading-heavy work to a cheaper model.** Delegated research work is mostly searching, reading, and extracting: many input tokens, little hard reasoning. Create a second agent on a smaller current-generation model (Claude Haiku 5.5, or Claude Sonnet 5.6 when the worker needs more judgment) with a narrow `system` prompt and only the tools it needs, and list it next to `self`. A roster entry is only a reference: the worker runs on its own `model`, `system`, and `tools`, and its tokens are billed at its own model's rates. The large model spends its tokens on planning, checking, and synthesis; the small model does the bulk reading.

```python
worker = client.beta.agents.create(
    name="Web researcher",
    description="Fast, low-cost, read-only researcher. Give it one well-scoped question; it searches, reads, and reports findings with sources.",
    model="claude-haiku-5-5",
    system="Answer exactly the question you are given. Search and read as much as you need, then report concise findings with a source URL or file path for every claim.",
    tools=[{
        "type": "agent_toolset_20260401",
        "default_config": {"enabled": False, "permission_policy": {"type": "auto"}},
        "configs": [{"name": n, "enabled": True} for n in ("read", "glob", "grep", "web_fetch", "web_search")],
    }],
)

lead = client.beta.agents.create(
    name="Research lead",
    description="Plans and synthesizes research. A copy can be spawned to own one large sub-analysis.",
    model="claude-opus-5-6",
    system="Plan the work. Delegate each independent, reading-heavy question to Web researcher, one self-contained task per spawn, several in parallel. When there are more questions than a few spawns can cover, start a workflow run that gives each to Web researcher. Keep verification and the final synthesis for yourself; spawn a copy of yourself only for a sub-analysis that needs your full capability.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": True} for n in ("web_fetch", "web_search")]}],  # the lead verifies sources itself
    multiagent={"type": "multiagent_20261001",  # reading goes to the cheaper worker, in threads and in runs
                "subagents": {"type": "enabled", "predefined_agents": [worker.id, {"type": "self"}],
                              "inline_agents": {"type": "disabled"}},
                "workflows": {"type": "enabled", "predefined_agents": [worker.id],
                              "inline_agents": {"type": "disabled"}}},
)
```

**Step 3 - add dedicated specialists.** When the sub-tasks call for different skills, give each its own agent - its own model, a narrow `system` prompt, and only the tools it needs - and roster them by ID next to `self`. Here the lead makes a change itself, sends the same review brief to several read-only reviewer threads for independent passes (one rostered agent can be spawned many times), and hands a test writer a self-contained brief; it then de-duplicates the findings, checks each against the code, and keeps the fix and the summary for itself.

```python
reviewer = client.beta.agents.create(
    name="Concurrency reviewer",
    description="Read-only reviewer for race conditions, deadlocks, lost updates, and retry/idempotency bugs. Give it the changed file paths and the invariants that must hold; it reports findings with file:line evidence. Spawn several on the same change for independent reviews.",
    model="claude-sonnet-5-6",
    system="Review only the files you are pointed at. Look for concurrency bugs: unsynchronized shared state, lock ordering, non-atomic read-modify-write, retries without idempotency. Report each finding as file:line, the interleaving that triggers it, and a suggested fix; say plainly if you found none.",
    tools=[{"type": "agent_toolset_20260401", "default_config": {"enabled": False, "permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": True} for n in ("read", "glob", "grep")]}],
)
test_writer = client.beta.agents.create(
    name="Test writer",
    description="Writes and runs tests. Give it the module path, the behavior to pin down, and the test command; it adds test files, runs them, and reports results with output.",
    model="claude-sonnet-5-6",
    system="Write focused tests for the behavior you are given, run them with the command you are given, and report pass/fail, the relevant output, and the paths of files you added. Do not edit non-test code; if the code under test looks wrong, report that instead.",
    tools=[{"type": "agent_toolset_20260401", "default_config": {"enabled": True, "permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": False} for n in ("web_fetch", "web_search")]}],
)
lead = client.beta.agents.create(
    name="Engineering lead",
    description="Plans and makes code changes and integrates specialist reports. A copy can be spawned to own one independent change.",
    model="claude-opus-5-6",
    system="Make the change yourself. Then, in parallel, send the changed paths and invariants to three Concurrency reviewers and the module path and test command to Test writer. When the change touches more files than three reviewers can cover, start a workflow run that gives each file to a Concurrency reviewer instead. Merge and de-duplicate the reviewers' findings, check each against the code before acting on it, fix, and have Test writer re-run. Keep design decisions and the final summary for yourself.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": False} for n in ("web_fetch", "web_search")]}],
    multiagent={"type": "multiagent_20261001",  # only the listed agents, no inline ones
                "subagents": {"type": "enabled", "predefined_agents": [reviewer.id, test_writer.id, {"type": "self"}],
                              "inline_agents": {"type": "disabled"}},
                "workflows": {"type": "enabled", "predefined_agents": [reviewer.id],
                              "inline_agents": {"type": "disabled"}}},
)
```

The same shape fits a pipeline of different specialists: a fast document extractor (for example on Claude Haiku 5.5) that writes one JSON file per input document, a verifier that checks each file against its source, and a lead that applies the corrections and writes the final table to `/mnt/session/outputs/`. Put the input and output paths in every task: threads share the container's filesystem, not each other's conversation.

**Declaring a roster in full** — string shorthand (latest version), pinned version, and `self`, with inline agents off under both `subagents` and `workflows`:

```python
orchestrator = client.beta.agents.create(
    name="Engineering lead",
    model="claude-opus-5-6",
    system="You coordinate engineering work. Delegate code review to the reviewer and test writing to the test agent. For a change across many files, start a workflow run that reviews them in parallel.",
    tools=[{"type": "agent_toolset_20260401",
            "default_config": {"permission_policy": {"type": "auto"}},
            "configs": [{"name": n, "enabled": False} for n in ("web_fetch", "web_search")]}],
    multiagent={
        "type": "multiagent_20261001",
        "subagents": {
            "type": "enabled",
            "predefined_agents": [
                reviewer.id,                                            # bare string - latest version
                {"type": "agent", "id": test_writer.id, "version": 4},  # pinned version
                {"type": "self"},                                       # the coordinator itself
            ],
            "inline_agents": {"type": "disabled"},                      # only the listed agents
        },
        "workflows": {"type": "enabled", "predefined_agents": [reviewer.id],
                      "inline_agents": {"type": "disabled"}},           # runs use the reviewer too
    },
)

session = client.beta.sessions.create(
    agent=orchestrator.id, environment_id=env.id, async_tools={"type": "enabled"},
    budget={"type": "limit", "max_list_cost": {"amount": "2500", "currency": "USD"}},
)
```
