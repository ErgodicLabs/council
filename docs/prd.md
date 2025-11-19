# `council` – Multi-Agent PRD

## 1. Purpose

`council` is a local tool that connects multiple CLI-based LLM agents (N ≥ 2) and a human via text. It starts processes, routes lines between them, and logs everything. It does not interpret content.

---

## 2. Scope

In scope:
- Run multiple agents as local OS processes.
- Define agents as shell commands (e.g. `"claude"`, `"codex"`).
- Route newline-delimited UTF-8 text between agents and the human.
- Single-terminal TUI for input, live view, basic status.
- Log messages and simple system events.
- Manual lifecycle control: start, stop, restart, add, remove agents at runtime.

Out of scope:
- Networked/remote agents.
- GUI/web UI.
- Agent memory, vector stores, long-term state.
- Any high-level coordination logic (planning, roles beyond labels).

---

## 3. Agent model

Config per agent:
- `name: String` (unique)
- `cmd: String` (shell command)
- `role: String` (optional, informational)
- `startup_prompt: String` (optional; sent once after preamble on start/restart)

Contract:
- stdin: UTF-8 text lines (newline-terminated).
- stdout: UTF-8 text lines. `council` treats all stdout uniformly; prompts to the user are just text in the TUI.

`council` assumes no protocol beyond lines of text.

---

## 4. Behavior and commands

Routing:
- Default: broadcast. Each line from agent A is sent to all agents B ≠ A.
- Directed messages: lines starting with `@<name>` are sent only to the named agent(s); other lines use the default policy.
- Human messages:
  - `/all <text>` → broadcast.
  - `/@<name> <text>` → single agent.
  - Bare `<text>` → treated as `/all <text>`.

Human TUI:
- Shows a live stream of non-muted messages and simple system events.
- Single input line accepts:
  - `/all <text>` – send to all agents.
  - `/@<name> <text>` – send to one agent.
  - `/preamble <name1> [<name2> ...]` – send the current system preamble to selected agents.
  - `/minutes <name1> [<name2> ...]` – send a minutes/log block to selected agents.
  - `/agents` – list agents and status (running/stopped/crashed/muted).
  - `/add <name> <cmd>` – start a new agent and add it.
  - `/remove <name>` – stop and remove an agent.
  - `/mute <name>` / `/unmute <name>` – control console visibility for that agent.
  - `/restart <name>` – restart an agent.
  - `/quit` – stop all agents and exit.
- Any other line is `/all <text>`.

System preamble:
- `council` holds a configurable `system_preamble` string describing:
  - `council`’s existence and purpose.
  - Current agent list and names/roles.
  - Routing policy and behavioral expectations.
- On agent start/restart, `council` SHOULD send `system_preamble` to that agent before normal traffic.
- `/preamble` re-sends `system_preamble` to selected agents.

Minutes:
- `council` can generate a text "minutes" block from the session log (full or recent window; exact policy is an implementation detail).
- `/minutes <name1> [<name2> ...]` sends this block to selected agents as normal input.

---

## 5. Processes, IO, and failures

- `council` starts each agent as a child process using its `cmd`.
- For each agent, `council` maintains a writable stdin handle and a readable stdout handle.
- `council` continuously reads stdout lines from each agent, tags them with the source agent’s name, and passes them into the routing logic.
- When routing sends text to an agent, `council` writes that text as a newline-terminated line to the agent’s stdin.
- Write ends are kept open; agents should not see EOF unless explicitly stopped.
- If an agent exits, `council` logs the exit code and relevant details and keeps running.
- There is no automatic restart. Restart happens only when the user calls `/restart <name>`.

