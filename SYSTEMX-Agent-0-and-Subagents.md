# Agent 0 and Subagents

This page is the hub for the SYSTEMX coordination model.

Use these pages together:

- [Host Swarm: Agent 0, X/Y/Z and Alpha](https://github.com/WayneTechLab/WebAppX/wiki/SYSTEMX-Swarm)
- [Agent 0 Operating Model](https://github.com/WayneTechLab/WebAppX/wiki/SYSTEMX-Agent-0-Operating-Model)
- [How Subagents Work](https://github.com/WayneTechLab/WebAppX/wiki/SYSTEMX-How-Subagents-Work)
- [Starter Prompts and Smart Routing](https://github.com/WayneTechLab/WebAppX/wiki/SYSTEMX-Starter-Prompts-and-Smart-Routing)

## Core model

Agent 0 is the accountable coordinator. Subagents are bounded workers. Agent 0
keeps the wide view of the mission, assigns lanes, collects evidence, and owns
integration and release decisions. Subagents work inside narrow scopes and
report back in compact packets.

## Why SYSTEMX separates the roles

- Agent 0 protects the wide mission context.
- Subagents reduce parallel research or implementation time.
- `.SYSTEMX` keeps the durable record outside ephemeral chat history.
- The local message bus helps long missions stay compact and replayable.

## Working order

1. Read selected managed instructions and the explicitly selected project records. Adopted task state belongs in `WORK/TASKS.json`; the reusable template keeps blank seeds and tracks its host execution plan separately.
2. Let Agent 0 assign a bounded wave and lane.
3. Use subagents only when a narrow lane benefits from parallel work.
4. Route work to the cheapest effective tool first: scripts, CLI, local files,
   SDKs, APIs, MCP, then broader LLM reasoning only when needed.
5. Archive old coordination traffic so token drag stays low over time.

## Host swarm extension

The [host swarm](https://github.com/WayneTechLab/WebAppX/wiki/SYSTEMX-Swarm) keeps Agent 0 as the only canonical integration
writer. X observes, Y owns bounded independent CLI worktrees, Z reviews and Alpha
checks aggregate conditions and a current bounded lease. Automatic merge still
requires exact repository/head/base, accepted independent review, passing required
checks and provider protection. A merged PR does not establish task acceptance,
cleanup or production operation.
