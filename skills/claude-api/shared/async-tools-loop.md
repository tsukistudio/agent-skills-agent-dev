# Async tools: complete loop and SDK forms

Detail for `shared/async-tools.md`. Open when writing or adapting the manual loop, in Python or another SDK, or adding a beta feature to it.

## A complete loop (Python)

This loop is based on the program in the docs tutorial, "Build an async tool loop" (URL under "Docs" in `shared/async-tools.md`). It keeps going when Claude ends its turn while a call runs. To wait for a result, Claude calls `wait` or ends its turn, and the loop handles both. What it does after each response depends on the response:

| Claude's response | What the loop does |
| --- | --- |
| Calls `run_tests` | Starts the tests and answers right away with a running result. |
| Calls a quick tool | Answers right away with a final result even while the tests are running. |
| Calls only `wait` with no call running | Answers right away. |
| Calls only `wait` while a call is running | Leaves the wait call unanswered (holds it) until a running call finishes or the time limit passes. Then, it answers the wait call and sends the late results in the same message. |
| Calls `wait` and another tool | Answers every call right away. Holding the wait call would delay the other tool's first result. |
| Ends its turn while a call is running | Waits up to 30 minutes for a running call to finish and then sends the late results. If none finishes in that time, it ends. |
| Ends its turn with no call running | Ends. |
| Stops for another reason, such as `max_tokens` | Ends and leaves the response out of `messages`. |

The client retries a failed request up to 10 times, where the SDK's default is 2. That way, a short API overload doesn't end the loop while a call is running.

When the loop answers calls, late results that are ready go in the same message. When the loop stops, even after a failed request or an error during a wait, the `finally` block adds to `messages` the final results that the loop didn't send. It also stops the work of each running call and ends the call with a `failed` result in `messages`. The loop stores a response only once each of its calls has a result, so an error during a hold can't leave a call unanswered. A held wait call isn't in `messages` when the loop stops, so it needs no answer.

To stay short, the program leaves these things out:

- **Progress updates.** To send them, change the code that waits for and collects results (`take_finished`). It handles only calls that finish, so make it handle new output too, and collect that output as "Send progress updates" in `shared/async-tools.md` says. Then, change `add_results`: follow "After a response that you leave out" in `shared/async-tools-compatibility.md`. `add_results` has to tell a call's first running result from a progress update, and `status` is the same in both. If it skips an update, keep the update's output and send no request. Decide whether to skip an update only after `add_response`: during a hold, the response isn't stored yet, so `last_results` still has the results before it.
- **The user's messages.** The program sends one message from the user at the start. `add_results` expects only results in the last message, and it rebuilds that message. To accept more messages, store the user's text apart from the results. Have `add_results` build each `user` message and put the text after the results. Also, stop waiting when the user sends a message. Do this both in a hold and after Claude ends its turn. "Answer a wait call" and "Continue after Claude ends its turn" in `shared/async-tools.md` say what to send, and the first has text to add to the wait call's answer if a call stays running.
- **Failed requests.** The program's 10 retries usually take under a minute, or longer if the API says how long to wait. If the last one fails too, or the SDK doesn't retry the error, the loop ends, and the `finally` block stops the running work. If your work has to outlast that, catch overload and connection errors. Then, send the request again while calls are running, with a delay and a limit. This is an exception to this skill's advice against a retry loop around the SDK: it keeps the running work alive.
- **Server tools, the MCP connector and programmatic tool calling.** With them, add the cases of "With server tools in the request" in `shared/async-tools-compatibility.md`.
- **This skill's defaults, such as the `thinking` parameter and `fallbacks`.** A response can have thinking blocks, so store each response's whole `content`, as the loop does. The loop prints only `text` blocks, so text that comes back as a `thinking` block isn't shown ("Show Claude's text to the user" in `shared/async-tools-safety.md`). For `fallbacks`, see the paragraph on beta features under the SDK table.

The tutorial has a program like this one in Python, TypeScript, C#, Go, Java, PHP, Ruby and Rust, in five parts that go in one file in order. It leaves out the same things. For another language, add `?sdk_languages=<name>` to the tutorial's URL (`typescript`, `csharp`, `go`, `java`, `php`, `ruby` or `rust`), and start from that program. If your fetch tool summarizes pages, ask it for the code word for word. If the fetch fails or has no program in your language, adapt this loop with the SDK table under it. Either way, if a quick tool fails or a slow tool can't start, answer the call with a `failed` result, as this loop does. Don't let the error end the loop. For your own tools, the tutorial's programs leave that step to you.

```python
import threading
import time
from concurrent import futures

import anthropic
from anthropic.types import ContentBlock, MessageParam, ToolResultBlockParam, ToolUnionParam

client = anthropic.Anthropic(max_retries=10)  # the SDK's default is 2, and a short API overload would then end the loop while a call is running
MAX_WAIT_SECONDS = 600  # the longest single wait: the API tells Claude, this code applies it
MAX_IDLE_SECONDS = 1800  # how long to keep going after Claude ends its turn: set it longer than your slowest tool takes

tools: list[ToolUnionParam] = [
    {
        "name": "run_tests",
        "description": "Run the test suite of one package. A run takes minutes.",
        "input_schema": {"type": "object", "properties": {"package": {"type": "string"}}, "required": ["package"]},
    },
    {"type": "wait_20261101", "name": "wait", "max_wait_seconds": MAX_WAIT_SECONDS},
]
messages: list[MessageParam] = [{"role": "user", "content": "Run the tests of the api package and tell me what failed."}]
last_results: dict[str, ToolResultBlockParam] = {}  # by tool_use id: the results in the last message while no response from Claude follows it
executor = futures.ThreadPoolExecutor()
running: dict[str, futures.Future[str]] = {}  # by tool_use id: the calls whose final result isn't in messages
packages: dict[str, str] = {}  # by tool_use id: what identifies each running call's work, for the result if the call fails or you stop it
stop = threading.Event()


def run_tests(package: str) -> str:
    # A stand-in for the slow work. Give yours a time limit so that every call ends, and make it stop when `stop` is set, child processes included.
    if stop.wait(timeout=10):
        raise RuntimeError("The test run was stopped.")
    output = "227 passed, 1 failed (test_login)"
    # Repeat what identifies the work, which can help Claude tell calls apart. For an error, `take_finished` adds it.
    # Real output is untrusted text: say where it came from and escape its angle brackets, in an error that quotes it too.
    return f"Output of the tests of {package}:\n" + output.replace("<", "&lt;").replace(">", "&gt;")


def first_result(name: str, tool_use_id: str, tool_input: dict[str, object]) -> ToolResultBlockParam:
    if name == "run_tests":  # a slow tool: start the work and answer right away with a running result
        package = tool_input.get("package")
        if not isinstance(package, str):
            return {"type": "tool_result", "tool_use_id": tool_use_id, "content": "Missing input: package", "status": "failed"}
        # A risky tool checks its approval and its values against your own records here: see "Handle tool output safely" in shared/async-tools-safety.md.
        packages[tool_use_id] = package
        running[tool_use_id] = executor.submit(run_tests, package)
        return {"type": "tool_result", "tool_use_id": tool_use_id, "content": f"Started the tests of {package}. They are still running.", "status": "running"}
    # Run a quick tool here and return a final result, as for any tool call.
    return {"type": "tool_result", "tool_use_id": tool_use_id, "content": f"Unknown tool: {name}", "status": "failed"}


def take_finished(seconds: float) -> list[ToolResultBlockParam]:
    # Wait until a running call finishes, for `seconds` at the most, and return the final results of the calls that have finished.
    futures.wait(running.values(), timeout=seconds, return_when=futures.FIRST_COMPLETED)
    results: list[ToolResultBlockParam] = []
    for tool_use_id, future in list(running.items()):
        if future.done():
            del running[tool_use_id]
            package = packages.pop(tool_use_id)
            error = future.exception()
            if error is None:
                results.append({"type": "tool_result", "tool_use_id": tool_use_id, "content": future.result()})
            else:
                results.append({"type": "tool_result", "tool_use_id": tool_use_id, "content": f"{package}: {type(error).__name__}: {error}", "status": "failed"})
    return results


def add_response(content: list[ContentBlock]) -> None:
    if content:  # leave an empty response out of messages
        messages.append({"role": "assistant", "content": content})
        last_results.clear()


def add_results(results: list[ToolResultBlockParam]) -> None:
    # With no response since the last results, these go in that same message, and a newer result of a call replaces the older one.
    # Replacing is right when a final result follows a first running result, the only case in this program.
    # If you send progress updates, follow "After a response that you leave out" in shared/async-tools-compatibility.md.
    if last_results:
        messages.pop()
    for result in results:
        last_results[result["tool_use_id"]] = result
    messages.append({"role": "user", "content": list(last_results.values())})


def run_loop() -> None:
    while True:
        response = client.messages.create(model="claude-opus-5-6", max_tokens=16000, tools=tools, messages=messages)
        for block in response.content:
            if block.type == "text":
                print(block.text)
        if response.stop_reason not in ("tool_use", "end_turn"):
            print(f"Claude stopped early: {response.stop_reason}")
            return  # for example max_tokens, which can cut a tool call short: leave the response out of messages
        calls = [block for block in response.content if block.type == "tool_use"]
        if not calls:  # Claude ended its turn: keep going while a call is running
            add_response(response.content)
            late_results = take_finished(MAX_IDLE_SECONDS)
            if not late_results:
                return
            add_results(late_results)
            continue
        limit = 0
        if all(call.name == "wait" for call in calls):  # hold a wait call only if the response calls nothing else
            timeouts = [call.input.get("timeout_seconds") for call in calls]
            limit = min([MAX_WAIT_SECONDS, *(t for t in timeouts if isinstance(t, int))])
        hold_start = time.monotonic()
        late_results = take_finished(limit)  # with a limit of 0, this only collects the calls that have finished
        held_seconds = int(time.monotonic() - hold_start)
        first_results: list[ToolResultBlockParam] = []
        for call in calls:
            if call.name != "wait":
                try:
                    first_results.append(first_result(call.name, call.id, call.input))
                except Exception as error:  # a tool's own error becomes a failed result: leaving the loop here would lose this response and late_results
                    first_results.append({"type": "tool_result", "tool_use_id": call.id, "content": f"{type(error).__name__}: {error}", "status": "failed"})
        # This program takes no user messages. If yours does, and one ends the hold while a call stays running,
        # add the text in "Answer a wait call" (shared/async-tools.md) to wait_answer.
        if late_results:
            wait_answer = "A result arrived."
        elif running:
            wait_answer = f"No news. The wait ended after {held_seconds} seconds."
        else:
            wait_answer = "No call is running."
        first_results.extend({"type": "tool_result", "tool_use_id": call.id, "content": wait_answer} for call in calls if call.name == "wait")
        add_response(response.content)  # stored only now, so that an error during the hold leaves no call unanswered
        add_results([*first_results, *late_results])


try:
    run_loop()
finally:  # no request is sent here: the results matter if the conversation is sent again later
    unsent = take_finished(0)
    for tool_use_id in running:
        content = f"{packages[tool_use_id]}: This tool call was stopped before it finished. Its outcome is unknown."
        unsent.append({"type": "tool_result", "tool_use_id": tool_use_id, "content": content, "status": "failed"})
    running.clear()
    packages.clear()
    stop.set()
    executor.shutdown(wait=False, cancel_futures=True)
    if unsent:
        add_results(unsent)
    # To send the conversation again later, save messages here, even if the loop failed.
```

The client, the wait tool and `status` in the other SDKs:

| SDK | Client with 10 retries | Wait tool in `tools` | `status` on a `tool_result` |
| --- | --- | --- | --- |
| TypeScript | `new Anthropic({ maxRetries: 10 })` | `{ type: "wait_20261101", name: "wait", max_wait_seconds: 600 }` in an `Anthropic.ToolUnion[]` | `status: "running"` on an `Anthropic.ToolResultBlockParam` |
| C# | `AnthropicClient client = new() { MaxRetries = 10 };` | `new WaitTool20261101 { MaxWaitSeconds = 600 }` in a `List<ToolUnion>` | `Status = ToolResultBlockParamStatus.Running` on a `ToolResultBlockParam` |
| Go | `anthropic.NewClient(option.WithMaxRetries(10))` | `{OfWaitTool20261101: &anthropic.WaitTool20261101Param{MaxWaitSeconds: anthropic.Int(600)}}` | `Status: anthropic.ToolResultBlockParamStatusRunning` on an `anthropic.ToolResultBlockParam` |
| Java | `AnthropicOkHttpClient.builder().fromEnv().maxRetries(10).build()` | `ToolUnion.ofWaitTool20261101(WaitTool20261101.builder().maxWaitSeconds(600L).build())` | `.status(ToolResultBlockParam.Status.RUNNING)` on `ToolResultBlockParam.builder()` |
| PHP | `new Client(requestOptions: ['maxRetries' => 10])` | `WaitTool20261101::with(maxWaitSeconds: 600)` (`Anthropic\Messages\WaitTool20261101`) | `status: Status::RUNNING` in `ToolResultBlockParam::with(...)` (`Anthropic\Messages\ToolResultBlockParam\Status`) |
| Ruby | `Anthropic::Client.new(max_retries: 10)` | `{type: "wait_20261101", name: "wait", max_wait_seconds: 600}` | `status: "running"` |
| Rust | `anthropic::ClientBuilder::from_env().max_retries(10).build()?` | `.add_tool(WaitTool20261101::new().max_wait_seconds(600))` | `call.result("...").status(ToolResultBlockParamStatus::Running)`; not `error_result()`, which sets `is_error` |

A block can't have both `status` and `is_error`. If an SDK helper sets `is_error` for you, build the `tool_result` block yourself without the helper.

To use a beta feature with async tools, such as server-side `fallbacks`, call `client.beta.messages.create` and send that feature's beta header ("Use with other features" in `shared/async-tools-compatibility.md` has the rule for fallback models). Async tools themselves still need neither. In the Python and TypeScript SDKs, the beta types have `status` and the wait tool too, so in the program only the `create` call and the type names change. In Python, the loop's types become `BetaToolUnionParam`, `BetaMessageParam`, `BetaToolResultBlockParam` and `BetaContentBlock`, from `anthropic.types.beta`. In TypeScript, the tutorial program's types become `Anthropic.Beta.BetaToolUnion`, `Anthropic.Beta.BetaMessageParam`, `Anthropic.Beta.BetaToolResultBlockParam` and `Anthropic.Beta.BetaContentBlock`.
