---
title: Agent Skills
page_title: Fiddler Everywhere Agent Skills – Automate MCP Setup and Traffic Analysis in LLM-Powered Coding Tools
description: "Install and use official Fiddler Everywhere agent skills to automate MCP server configuration, HTTPS traffic analysis, and Fiddler installation in GitHub Copilot, Claude Code, Cursor, and OpenAI Codex CLI."
slug: fiddler-agent-skills
publish: true
position: 15
---

# Agent Skills

Agent skills give your coding assistant instructions for working with Fiddler Everywhere through its [MCP server](slug://fiddler-mcp-server). The official [Fiddler Agent Skills repository](https://github.com/telerik/fiddler-agent-tools) provides skills for setup, installation, and traffic analysis:

| Skill | Purpose |
|:------|:--------|
| [`fiddler-download-setup`](https://github.com/telerik/fiddler-agent-tools/tree/master/skills/fiddler-download-setup) | Install Fiddler Everywhere and configure MCP. |
| [`fiddler-mcp-setup`](https://github.com/telerik/fiddler-agent-tools/tree/master/skills/fiddler-mcp-setup) | Connect a supported coding assistant to Fiddler MCP. |
| [`fiddler-traffic-debugging`](https://github.com/telerik/fiddler-agent-tools/tree/master/skills/fiddler-traffic-debugging) | Analyze captured HTTP traffic and identify issues. |

>tip You can also [create your own custom skills](slug://fiddler-creating-custom-skills) to tailor Fiddler-powered workflows to your specific needs.

## Prerequisites

- Fiddler Everywhere **Pro** or higher subscription for MCP access.
- A supported coding tool (see [Supported Tools](#supported-tools)).
- **Node.js** installed to use the `npx skills` installation method.

## Installation

The easiest way to install all skills is with the [`skills` CLI](https://skills.sh):

```bash
npx skills add telerik/fiddler-agent-tools/skills
```

To install only one skill, specify its name:

```bash
npx skills add telerik/fiddler-agent-tools --skill fiddler-mcp-setup
```

For manual installation, clone the [fiddler-agent-tools repository](https://github.com/telerik/fiddler-agent-tools) and copy the folders under `skills/` to the directory for your coding tool. Keep each skill's `SKILL.md` inside its own folder.

## Supported Tools

The Fiddler MCP setup skill supports GitHub Copilot in VS Code, Cursor, Claude Code, GitHub Copilot CLI, and Codex CLI. For manual installation, copy the skill folders under `skills/` to one of these directories:

| Coding tool | Skills directory |
|:------------|:-----------------|
| GitHub Copilot in VS Code | `~/.copilot/skills/` (`%USERPROFILE%\.copilot\skills\` on Windows) |
| GitHub Copilot CLI | `~/.copilot/skills/` (`%USERPROFILE%\.copilot\skills\` on Windows) |
| Cursor | `~/.cursor/skills/` (`%USERPROFILE%\.cursor\skills\` on Windows) |
| Claude Code | `~/.claude/skills/` |
| Codex CLI | `~/.codex/skills/` |

The `~` prefix represents your user home directory. Keep each skill's `SKILL.md` inside its own folder. The agent discovers and invokes installed skills when a request matches a skill description.

## Invoking Skills

Skills are triggered by describing your intent in natural language. Each skill includes a description that helps the agent recognize when it should be applied. The table below shows the typical trigger phrases for each skill.

| Skill | When the Agent Invokes It | Example Trigger Phrase |
|:------|:--------------------------|:-----------------------|
| `fiddler-download-setup` | Fiddler Everywhere is not installed | *"Download and install Fiddler Everywhere"* / *"Set up Fiddler from scratch"* / *"Get started with Fiddler"* |
| `fiddler-mcp-setup` | MCP tools are unavailable, auth errors, first-time setup | *"Set up Fiddler MCP"* / *"Connect Fiddler to my IDE"* / *"I cannot see Fiddler tools"* |
| `fiddler-traffic-debugging` | After running a feature you want to debug or verify via HTTP traffic | *"Debug the HTTP calls my feature made"* / *"Check what requests my app sent"* / *"Analyze the captured traffic"* |

---

## Available Skills

Each skill below includes its purpose, the steps it performs, and example trigger phrases.

### fiddler-download-setup

**Purpose**: Automates the complete first-time installation of Fiddler Everywhere on macOS, Linux, or Windows — from downloading the installer to launching the application. Once Fiddler is running, the skill automatically chains into MCP configuration so your coding tool can start using Fiddler tools immediately.

**What it does**:
1. Checks whether Fiddler Everywhere is already installed.
2. Detects the operating system and resolves the latest version from the official manifest.
3. Downloads the installer for your platform.
4. Runs a silent installation (with a native macOS privilege prompt where required).
5. Launches Fiddler Everywhere.
6. Automatically chains into the `fiddler-mcp-setup` workflow to configure the MCP server for your coding tool.

**When to use**: Use this skill when a developer does not have Fiddler Everywhere installed yet and wants to go from zero to a running, MCP-connected Fiddler instance in one step.

**Typical invocation**: *"Download Fiddler Everywhere"*, *"Install Fiddler for me"*, *"Get started with Fiddler"*, *"Set up Fiddler from scratch"*

---

### fiddler-mcp-setup

**Purpose**: Connects a supported coding assistant to Fiddler Everywhere MCP by detecting the server settings, generating or reusing an API key, and writing the client configuration. It adds project-level configuration to `.gitignore` to help keep the key out of source control.

**What it does**:
1. Verifies Fiddler Everywhere is installed and running.
2. Detects the coding tool (VS Code, Claude Code, Cursor, GitHub Copilot CLI, or Codex CLI).
3. Checks whether a Fiddler MCP config already exists.
4. Discovers the MCP port (default `8868`) and confirms it is reachable.
5. Calls the Fiddler key-management endpoint to retrieve or generate a unique API key.
6. Probes the server with the key to confirm the connection is valid.
7. Writes the correct config file for the detected tool with the right JSON (or TOML) schema.
8. Appends the config file to `.gitignore` if the file is inside a project directory.
9. Initiates the Fiddler login flow if the user is not yet authenticated.

**When to use**: Use this skill whenever the Fiddler MCP tools are not available in a session, on first-time setup, or when you encounter authentication errors connecting to Fiddler.

**Typical invocation**: *"Set up Fiddler MCP"*, *"I cannot see Fiddler tools"*, *"Connect Fiddler to VS Code"*, *"tool not found error"*

---

### fiddler-traffic-debugging

**Purpose**: Analyzes the HTTPS traffic captured by Fiddler Everywhere after you run a feature or user flow, and produces a structured debugging report grouped by endpoint — flagging failures, auth errors, retries, performance issues, and slow calls. For LLM/agent sessions captured in the **Agent Calls** section, the corresponding data (cost, latency, messages, tool calls, and model configuration) is also available in the Fiddler Everywhere UI through the [**Agent Inspector**](slug://inspector-types#agent-inspector) tab.

**What it does**:
1. Calls `get_status` to confirm Fiddler is reachable and capturing.
2. Calls `get_sessions_count` to check that traffic was captured.
3. Calls `get_sessions` to retrieve the captured session list.
4. Optionally uses `apply_filters` to narrow a large or noisy capture to the relevant traffic.
5. Groups sessions by endpoint (host + normalized path).
6. Calls `get_session_details` for failures, slow calls, and representative successful requests.
7. Produces a plain-language verification report with verdict, endpoint summary, timing, status-code distribution, and a flagged issues list.

**Output format**:
```txt
Traffic Debugging Report

Overall verdict: [Feature appears healthy / partially successful / likely failed / Inconclusive]

Traffic window: [description of the analyzed capture window]

Endpoint summary:
- METHOD HOST /normalized/path
  Calls: N  |  Statuses: 200 x3, 401 x1  |  Timing: avg Xms, max Yms
  What happened: [plain-language summary]

Possible issues:
- ⚠️ [Endpoint] [Issue name] — [explanation]

Conclusion:
- [Short answer on whether the feature appears to work correctly]
```

**When to use**: Run this skill after executing a feature, clicking a UI flow, or running an integration test — whenever you want to debug, verify, or analyze the HTTP calls your application made.

**Typical invocation**: *"Debug the HTTP calls my feature made"*, *"Check what requests my app sent"*, *"Did my login flow work correctly?"*, *"Analyze the captured traffic"*, *"Are there any errors in the captured traffic?"*

## See Also

* [Fiddler Everywhere MCP Server](slug://fiddler-mcp-server)
* [Prompt Library](slug://fiddler_ai_prompt_library)
* [Creating Custom Skills](slug://fiddler-creating-custom-skills)
