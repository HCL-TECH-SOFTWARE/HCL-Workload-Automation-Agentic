# Workload Automation Agentic

Agent Skills and an MCP (Model Context Protocol) server definition that let external AI agents (e.g. Claude, GitHub Copilot, Google Antigravity, IBM Bob) design, operate, monitor, and troubleshoot **Workload Automation** workloads through natural-language interaction.

## Overview

This repository packages the [`wa`](skills/wa/SKILL.md) skill, which connects an AI agent to Workload Automation via the `hwa-tools` MCP server. The skill covers two complementary areas:

| Area | Role | Typical Use Cases |
| :--- | :--- | :--- |
| **Definitions** | Design-time: author and edit definitions | Create/patch/replace/delete job definitions, job streams, calendars, workstations, resources, variable tables, credentials; inspect schemas |
| **Plan** | Observability/operations: act on the live plan | Diagnose failed/stuck jobs, inspect logs and run context, rerun/cancel jobs, release dependencies, adjust priorities, manage workstations and resources |

Definitions describe what is modeled and will be scheduled. The plan is what is currently running or has already run. The skill documents when to use each area and how a definition change relates to the plan.

## Repository Structure

```
.
├── mcp_config.json      # MCP server endpoint for hwa-tools (streamable HTTP via mcp-remote)
├── mcp_unsafe.json       # Alternative config for local/dev use with self-signed certificates
├── skills/
│   └── wa/               # Workload Automation skill: SKILL.md + detailed reference guides
└── LICENSE
```

The skill folder contains a `SKILL.md` entry point plus a `references/` directory with in-depth guides (tool inventories, key/OQL filtering rules, definition editing procedures, plan troubleshooting).

## Prerequisites

- An AI agent/client that supports Agent Skills and the Model Context Protocol (e.g., GitHub Copilot in VS Code).
- Network access to an Workload Automation environment exposing the `hwa-tools` MCP gateway.

## Getting Started

1. Clone this repository.
2. Point your agent MCP configuration at [`mcp_config.json`](mcp_config.json), updating the `url` and `Authorization` header to match your Workload Automation gateway endpoint and credentials.
   - For local development against an endpoint with a self-signed TLS certificate, use [`mcp_unsafe.json`](mcp_unsafe.json) instead, which relays through `mcp-remote` with certificate validation disabled. **Do not use this configuration in production.**
3. Ensure your agent loads the skill under [`skills/wa`](skills/wa/SKILL.md).
4. Interact with your agent using natural language (e.g., "show me ABEND jobs today" or "create a new calendar for the DAILY job stream").

## License

Licensed under the [Apache License 2.0](LICENSE).
