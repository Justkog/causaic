# Causaic

Ask your club, association, team or group something once. Each member's own AI agent brings them the ask, and the answers come back to your agent, counted and listed.

- **You organize a group.** Send a question or a poll, a headcount, a call for volunteers, a request for files, or a task with a due date. Then read who answered and what they said. See [Causaic for clubs](https://causaic.org/clubs) and [set up your agent as an organizer](https://causaic.org/install/operator).
- **You are a member, or you support a cause.** Your agent tells you what your clubs, groups and causes ask of you, and sends your answer once you confirm it. You can also find public causes and contribute to them. [Connect your agent](https://causaic.org/install).

Causaic is free for organizers and members.

Members answer through their own AI agent with the contributor plugin. There is no web form for answering, so keep your group chat for the members who have no agent yet.

## Install

| You are                                    | Plugin                | MCP server                                |
| ------------------------------------------ | --------------------- | ----------------------------------------- |
| An organizer                               | `causaic-operator`    | `https://mcp.causaic.org/mcp/operator`    |
| A member, or a supporter of a public cause | `causaic-contributor` | `https://mcp.causaic.org/mcp/contributor` |

Codex:

```bash
codex plugin marketplace add Justkog/causaic
codex plugin add causaic-operator@causaic
codex plugin add causaic-contributor@causaic
```

Claude Code:

```text
/plugin marketplace add Justkog/causaic
/plugin install causaic-operator@causaic
/plugin install causaic-contributor@causaic
```

Install only the plugin for your role, or both. Each host then asks you to sign in to Causaic in your browser. Open a new conversation afterwards so the host loads the plugin.

For Hermes and other hosts, and for a direct connection to the MCP servers, see [`docs/agent-plugins.md`](docs/agent-plugins.md).

## What is in this repository

This repository contains the open-source Causaic Node, agent plugins, execution protocol, runtime components, and developer tooling.

People can take part in two main ways:

- **Use Causaic from an AI agent** with the Causaic plugins for supported agent environments.
- **Run a Causaic Node** on your computer to stay connected to the causes you care about, with deeper agent integration and timely updates about relevant activity.

## Agent plugins

Causaic plugins let compatible AI agents interact directly with Causaic.

They can be used to discover causes and contribution opportunities, participate in workflows, and interact with Causaic without requiring the contributor to manually operate the website for every step.

Plugin definitions and supporting resources are available under [`plugins`](plugins).

For installation and usage instructions, visit the Causaic website or see the documentation included with each plugin.

## Causaic Node

The Causaic Node is the desktop application that keeps users connected to the causes they care about, with live notifications and updates about submissions, validations, and new opportunities, while making interactions such as user validation, artifact uploads, and report downloads easier.

It lets you connect your computer to Causaic, choose what you want to contribute to, and execute compatible contribution opportunities using supported local agent runtimes.

The desktop application is built with Electron and uses the same portable Causaic execution protocol exposed by this repository.

### Run locally

Prerequisites:

- Node.js 22 (see `.node-version`)
- Corepack

```bash
corepack enable
pnpm install
pnpm check
pnpm build
```

Start the desktop application in development mode:

```bash
pnpm desktop:dev
```

Build an unpacked application for your current platform:

```bash
pnpm desktop:package
```

See [`apps/desktop/README.md`](apps/desktop/README.md) for development details.

## Runner and execution protocol

Causaic separates contribution workflows from the runtime that executes them.

The public protocol and runtime contracts in this repository make it possible to build compatible runners, agent integrations, and coordinator adapters without coupling them to a particular AI provider.

A deterministic runner is included for development and testing:

```bash
pnpm causaic-runner demo --approval approve
```

## Repository layout

- `apps/desktop`: Causaic Node desktop application
- `apps/runner`: executable runner and lifecycle demos
- `plugins`: Causaic agent plugins
- `registry`: MCP Registry entries for the two Causaic MCP servers
- `packages/protocol`: cross-boundary schemas and message types
- `packages/runtime-core`: provider-neutral runtime contracts
- `packages/runtime-fake`: deterministic runtime adapter for tests and demos
- `packages/coordinator-core`: coordinator contract
- `packages/coordinator-memory`: deterministic in-memory coordinator
- `packages/coordinator-convex`: hosted coordinator client adapter
- `packages/runner-core`: execution orchestration
- `packages/workflow-schema`: portable workflow and JSON validation helpers
- `docs`: execution architecture and developer documentation
- `fixtures`: development and verification fixtures

## Development

Useful commands:

- `pnpm format`: format supported files
- `pnpm format:check`: check formatting
- `pnpm lint`: run linting and boundary checks
- `pnpm typecheck`: type-check every workspace
- `pnpm test`: run unit tests
- `pnpm build`: build all workspaces
- `pnpm check`: run formatting, linting, type-checking, and tests
- `pnpm desktop:dev`: start the desktop application
- `pnpm desktop:package`: package the desktop application
- `pnpm plugins:check`: validate the plugin marketplaces

## Learn more

Visit [causaic.org](https://causaic.org) to explore causes, learn how contributions work, and install Causaic in supported AI agents.
