# Open source at Techno Ventures

The tools we build for AI agents, and how to try each one.

| Project | What it does | Start here |
| --- | --- | --- |
| **[Smartware](https://github.com/technodotventures/smartware)** | Memory for AI agents that tracks sources, permissions and changes over time | [Run a local memory server](https://github.com/technodotventures/smartware#start-here-the-adoption-ladder) |
| **[Smartware connectors](https://github.com/technodotventures/smartware-connectors)** | OAuth, access grants and audit logs for MCP servers | [Grant temporary access to GitHub search](https://github.com/technodotventures/smartware-connectors#grant-access) |
| **[Loopy](https://github.com/technodotventures/loopy)** | Research loops that keep a change only when it passes your tests and benchmarks | [Define a loop](https://github.com/technodotventures/loopy/blob/main/examples/minimal.yml) |
| **[Expresso](https://github.com/technodotventures/expresso)** | A language for the rules an agent's action must pass before it runs | [Run the recovery demo](https://github.com/technodotventures/expresso#try-it) |
| **[Coffee skills](https://github.com/technodotventures/coffee-skills)** | Connects Claude Code, Codex and other MCP clients to Coffee | [Connect your client](https://github.com/technodotventures/coffee-skills/blob/main/agents.md#connect) |

They work together. We use Loopy to [measure Smartware's recall](https://github.com/technodotventures/smartware/blob/main/.loopy/evaluators/recall.py) within a 1,000-token budget.

Still on Smartware 0.x? Its [original TypeScript implementation](https://github.com/technodotventures/smartware-legacy) has its own repository.

## About this repository

It holds our [organization profile](profile/README.md) and the [contributing](CONTRIBUTING.md) and [security](SECURITY.md) guides for projects that don't have their own.

[Techno Ventures](https://techno.ventures/) · [All repositories](https://github.com/orgs/technodotventures/repositories) · [Contact](https://techno.meetcoffee.ai/forms/HwE4bWORqBSXcR)
