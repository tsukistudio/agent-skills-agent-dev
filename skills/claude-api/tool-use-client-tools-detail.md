# Tool Use Detail: Computer, Browser, Memory, Bash, and Text Editor Tools

Detail for `shared/tool-use-concepts.md`. Open when implementing computer use, browser use, the memory tool, or the Anthropic-defined bash/text-editor tools, including model/platform restrictions and executor security.

## Client-Side Tools: Computer Use

Computer use lets Claude interact with a desktop environment (screenshots, mouse, keyboard). It is a client-side tool - your application provides the environment and executes the actions Claude requests; Anthropic processes the screenshots and action requests in real time but does not host the environment or retain the data.

Computer use requires a sandboxed computing environment, such as a dedicated virtual machine or container with minimal privileges (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool#security-considerations`).

In Python and TypeScript, start with the SDK's computer toolset class (beta), which parses each action and builds its result: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk.md`.

**Two request shapes.** The current one is the **computer toolset** - GA, no beta header (models and platforms: the Computer Use row in `shared/live-sources.md`): one `tools` entry `{"type": "computer_toolset_20260801"}` with **no `name`** and no display dimensions, plus an optional `configs` map to turn member tools off (`{"zoom": {"enabled": false}}`; all 17 members, `zoom` included, are on by default). Claude's calls are `tool_use` blocks whose `name` is the member (`screenshot`, `left_click`, `type`, `zoom`, ...) carrying `"toolset_name": "computer"`, often several per turn; return one `tool_result` per call in the next `user` message, **each echoing `"toolset_name": "computer"`** (only `screenshot` / `zoom` need an image; `OK` suffices for the rest). Coordinates are in the pixel space of the full screenshots you return, also after a `zoom`, and screenshots must already fit the model's image limits. The earlier `computer_20251124` tool (beta `computer-use-2025-11-24`, a `name: "computer"` entry with `display_width_px` / `display_height_px`, actions in `input.action`) keeps working on the models and platforms that offer it, and the two forms can't share a request. **Claude Opus 5.5 accepts only the toolset on the Claude API and Google Cloud**: `computer_20251124` returns a 400 there, and Amazon Bedrock still accepts it (`shared/model-migration.md` -> Migrating to Claude Opus 5.5 -> Breaking change 4 has the request and agent-loop changes; test them on Claude Opus 5, which accepts both). **Claude Sonnet 5.5 accepts only the toolset on the Claude API and Google Cloud** (`computer_20251124` returns a 400 there; Amazon Bedrock still accepts it, and no platform accepts `computer_20250124`) - see `shared/model-migration.md` -> Migrating to Claude Sonnet 5.5 -> Breaking change 4. **Use the toolset on Claude Opus 5.6 and Claude Sonnet 5.6 too**: the earlier tools return a 400, on Amazon Bedrock as well.

**Claude Fable 5.2 and Claude Mythos 5.2 reject `computer_20251124` everywhere except Amazon Bedrock, and `computer_20250124` everywhere.** Wherever computer use is offered, including Claude Platform on AWS for Claude Fable 5.2, they take the toolset.

For full documentation (member reference, batch actions, scaling, the `computer_20251124` migration steps), fetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md`

---

## Client-Side Tools: Browser Use

The browser use tool lets Claude drive a browser your application runs. In Python and TypeScript, start with the SDK's browser toolset class (beta), which the tool runner can drive: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk.md`. The rest of this section is for handling the calls yourself. The tool runs on Claude Opus 4.8 and later, Sonnet 5 and later, Haiku 5.5, and Fable and Mythos models, and isn't available in Managed Agents. It is one `tools` entry, `{"type": "browser_toolset_20260801"}`, with **no `name`** and no beta header. Claude calls the toolset's member tools (`navigate`, `read_page`, `left_click`, `type`, `screenshot`, ...), often several per turn. Each call is a `tool_use` block whose `name` is the member tool, with `"toolset_name": "browser"` and only that tool's parameters in `input`. Run them in order and return one `tool_result` per call in the next `user` message, **each echoing `"toolset_name": "browser"`**; answer every call, or the next request is rejected. If a call fails, return `is_error: true` with a description for that block, stop there, and answer every later call in the turn with `is_error: true` and the exact text `Not executed: an earlier action in this turn failed.`

`javascript_exec`, `file_upload`, `read_console` and `read_network` are off by default. Turn one on with `configs`, as in `{"type": "browser_toolset_20260801", "configs": {"javascript_exec": {"enabled": true}}}`, only when your executor implements it and the task needs it. `javascript_exec` runs with the page's full privileges, so use it only in sessions that hold no credentials.

For full documentation (member reference, batch actions, targets and coordinates, tab state), fetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool.md`

---

## Client-Side Tools: Memory

The memory tool enables Claude to store and retrieve information across conversations through a memory file directory. Claude can create, read, update, and delete files that persist between sessions.

### Key Facts

- Client-side tool - you control storage via your implementation
- Supports commands: `view`, `create`, `str_replace`, `insert`, `delete`, `rename`
- Operates on files in a `/memories` directory
- The Python, TypeScript, Java, and C# SDKs provide helper classes/functions for implementing the memory backend

> **Security:** Never store API keys, passwords, tokens, or other secrets in memory files. Be cautious with personally identifiable information (PII) - check data privacy regulations (GDPR, CCPA) before persisting user data. The reference implementations have no built-in access control; in multi-user systems, implement per-user memory directories and authentication in your tool handlers.

For full implementation examples, fetch:

- Docs: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md`

---

## Client-Side Tools: Bash and Text Editor

The bash and text editor tools are **Anthropic-defined, schema-less** tools. Declare them by `type` and `name` only - the input schema is built into the model and cannot be modified. **Do not pass an `input_schema`**, and do not define a custom tool that happens to be named `"bash"` - that creates a user-defined tool without the built-in behavior.

Both are **client-executed**: Claude returns a `tool_use` block, your code performs the action locally, and you send back a `tool_result`. The API is stateless; your application maintains the shell session or filesystem between turns.

Anthropic hosts no sandbox for client-side tools. Any sandbox is yours to host, such as a container or a virtual machine for the bash tool (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool#security`).

### Bash tool declaration

```json
{"type": "bash_20250124", "name": "bash"}
```

| Language | Declaration |
|---|---|
| Python / TypeScript / Ruby / cURL | plain object `{"type": "bash_20250124", "name": "bash"}` |
| Go | `anthropic.ToolUnionParam{OfBashTool20250124: &anthropic.ToolBash20250124Param{}}` |
| Java | `.addTool(ToolBash20250124.builder().build())` from `com.anthropic.models.messages` |
| C# | `Tools = [new ToolBash20250124()]` from `Anthropic.Models.Messages` |
| PHP | `tools: [new \Anthropic\Messages\ToolBash20250124()]` |

Claude's `tool_use.input` contains either `{"command": "<string>"}` or `{"restart": true}`. Check for `restart` first (reset the session, return a confirmation string); otherwise run `command` and return combined stdout + stderr.

> **Security - commands are untrusted model output.** Run in an isolated environment (container, VM, or restricted user); apply an **allowlist** of permitted executables and reject shell operators (`&&`, `|`, `;`, `` ` ``, `$()`); set timeouts and resource limits; log every command. A blocklist is not sufficient.

### Text editor tool declaration

```json
{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}
```

Optional field: `max_characters` to cap `view` output. Java exposes a typed `ToolTextEditor20250728` builder (`com.anthropic.models.messages`); other statically-typed SDKs follow the same naming pattern - see the Anthropic-Defined Tools section in `{lang}/claude-api/tool-use.md` for the exact class.

> **Security - `path` is untrusted model output. Confine every file operation to a fixed project root.** Before executing any command, resolve the model-supplied `path` to its canonical form and verify it remains within your project root; reject the request if it escapes (`..`, symlinks, absolute paths outside the root, URL-encoded traversal like `%2e%2e%2f`). Use your language's built-in path utilities (e.g., Python `pathlib.Path.resolve()` then check `.is_relative_to(root)`). Never call `open()` / `writeFile` / `unlink` directly on the raw `path` value.

`tool_use.input.command` is one of:

| `command` | Other inputs | Action |
|---|---|---|
| `view` | `path`, optional `view_range` | Return file contents or directory listing |
| `create` | `path`, `file_text` | Create/overwrite file with `file_text`. Create a backup if the file already exists. |
| `str_replace` | `path`, `old_str`, `new_str` | Replace exactly one occurrence; error if 0 or >1 matches |
| `insert` | `path`, `insert_line`, `insert_text` | Insert `insert_text` after line `insert_line` (0 = beginning of file) |

For both tools, on error return `{"type": "tool_result", "tool_use_id": "...", "content": "<error text>", "is_error": true}` so Claude can recover.
