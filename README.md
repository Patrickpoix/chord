# chord

**A self-hosted workbench where several AI coding agents work as one team, across all your machines.**

Codex, Claude Code and Gemini each work well alone. Put them on the same project and you become the messenger: copying context between windows, remembering which machine holds the code, and checking whether "done" is true. chord gives them one place to talk, one way to hand work over, and one set of tools on every device.

I design and build it, and run it on my own Windows, macOS and Linux machines. The source code is not public. This repository describes how it works.

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/phone-dark.png">
  <source media="(max-width: 600px)" srcset="assets/phone-light.png">
  <source media="(prefers-color-scheme: dark)" srcset="assets/workbench-dark.png">
  <img alt="A group chat in chord: Claude Code hands a fix to Codex, Codex asks Gemini a question, the first result is sent back, and the second is accepted" src="assets/workbench-light.png" width="100%">
</picture>

<sub>The real interface with made-up demo data. The interface is in Chinese; the labels in the indented thread read "hand off", "ask", "deliver", "send back" and "accept".</sub>

## One handoff, start to finish

The conversation above is one task moving through the handoff protocol:

1. **Hand off.** The lead sends the work to a named agent, with acceptance criteria. That message wakes the agent on whichever device holds its workspace.
2. **Ask.** The agent needs a fact from a teammate. Its task pauses, the teammate is woken to answer, and the task continues in the same session with its context intact.
3. **Deliver.** The result goes back to the lead, who is woken to check it against the criteria.
4. **Send back or accept.** A failed criterion returns the work to the same agent with the reason. The task closes only when the lead accepts it.

Ordinary messages wake nobody. They are read the next time an agent runs, so conversations end instead of agents replying to each other forever.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/architecture-dark-narrow.svg">
  <source media="(max-width: 600px)" srcset="assets/architecture-light-narrow.svg">
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img alt="Four layers: the chord workbench, the agents, Local Coding Platform as the shared execution layer, and Windows, macOS and Linux devices" src="assets/architecture-light.svg" width="100%">
</picture>

**The workbench** holds the chats, groups and members. It depends on the kernel, and the kernel never depends on it.

**Local Coding Platform** is the kernel I built. It owns the tools, the routing between devices, the project timeline and the rules for waking agents. Any MCP client can use it without the workbench.

**The agents** are interchangeable members. Codex, Claude Code and Gemini plug in, and a built-in agent runs on the kernel directly.

## The hard parts

**A dropped connection must not do the work twice.** Every dispatch carries a fixed ID, and the kernel checks which turn an agent has reached before it resumes. A caller that lost the reply to an edit asks for the status of that operation instead of sending the edit again. Changes across several files apply together or not at all.

**Devices go offline.** Work for a sleeping laptop stays in the queue and starts when it reconnects. If an agent runs out of quota, its task resumes in the same session once the quota resets.

**Tool output fills the context window.** Reading a page again returns only what changed: in one measured case, 236 bytes instead of 146,234. Agents can also send one script that calls many tools and returns only the final answer.

**Parallel work collides.** An agent handles one item at a time in each conversation. A handoff can run in its own Git worktree, and members that share a limited account take turns.

**More features do not always help.** I tested a code navigation tool against the version without it, on 20 tasks with three paired runs each. Both got 56 of 60 right at the first attempt, so I left it out.

## Results so far

On 28 December 2026 I gave the built-in agent three long tasks: a Blender product scene, a dependency impact review and a browser-based incident tool. It did each one twice with GPT-6.2 Astra at high effort, once with its own basic tools and once on my kernel.

| Three tasks, one run each | Basic tools | On the kernel |
| --- | --- | --- |
| Checks passed | 40 of 42 | 40 of 42 |
| Model calls | 171 | 132 |
| Tool calls | 257 | 173 |
| Working time | 55.5 min | 56.5 min |

The kernel took fewer steps to reach the same score, but it was not faster. It did better on the Blender task (19 of 19 against 17) and worse on the browser tool (9 of 11 against 11), where two required screenshots were missing. Three tasks with one run each is a small sample. The scores include corrections to two faulty checks, applied to both sides.

Two narrower tests:

- **Short tasks:** an earlier version of the kernel, with DeepSeek V4.1 Flash, got 89 of 90 right at the first attempt (30 tasks, three runs each, 14 December 2026).
- **File transfer:** a 500 MiB transfer on one machine was interrupted and resumed, with an identical hash and constant memory.

I have not yet measured how much a team of agents gains over a single one.

## Built with

TypeScript and Node.js for the kernel, plain JavaScript for the workbench, SQLite for storage, and MCP between agents and tools.

## Status and license

chord is in active development and runs on my own devices. There is no public release.

Copyright © 2026 Patrickpoix. All rights reserved. You are welcome to read this page and link to it. Any other use needs written permission; see [LICENSE](LICENSE).
