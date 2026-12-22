---
title: Fiddler MCP Server
page_title: Fiddler Everywhere MCP Server – Connect LLM-Powered Coding Tools to Live HTTPS Traffic
description: "Install and configure the Fiddler Everywhere MCP server to give LLM-powered coding assistants (VS Code, Cursor, Claude Code, GitHub Copilot CLI, and Codex CLI) real-time access to captured HTTPS traffic for debugging, security analysis, and performance optimization."
slug: fiddler-mcp-server
publish: true
position: 1
previous_url: /mcp-server/fiddler-mcp-server
---

# Fiddler MCP Server

The Fiddler Everywhere MCP (Model Context Protocol) server lets you connect coding assistants and agent-powered tools, reaching new levels of developer productivity. The MCP server provides proprietary context to agent-powered IDEs, apps, and tools. You can use the Fiddler Everywhere MCP server for comprehensive analysis of captured HTTPS traffic, including web debugging, security highlights, performance reports, data extraction, and general usage. The Fiddler MCP enables you to successfully prompt more complex questions and tasks, and generate tailored code based on the information received from the captured HTTPS traffic.

## Prerequisites

To use the Fiddler Everywhere MCP server, you need:

- The latest version of Fiddler Everywhere.
- A Fiddler Everywhere Pro or higher subscription tier.
- An active internet connection.
- A unique API Key for the Fiddler Everywhere MCP server (generated within the application).
- A compatible MCP client (IDE, code editor, or app) that supports MCP tools.

## Installation

>tip The fastest way to configure the Fiddler MCP server in any supported coding tool is to use the **[fiddler-mcp-setup](slug://fiddler-agent-skills#fiddler-mcp-setup) agent skill**. It auto-discovers the port, retrieves your API key, writes the correct config file for your tool, and gitignores it — all in one step. If Fiddler Everywhere is not yet installed, start with the **[fiddler-download-setup](slug://fiddler-agent-skills#fiddler-download-setup) skill** instead.

### Automated Configuration via Fiddler Everywhere

Fiddler Everywhere provides a built-in one-click configuration option for the most popular coding agents. To use it:

1. Start the Fiddler Everywhere application.
2. Go to **Settings** > **MCP Server**.
3. Select the **Coding agent** tab.
4. Click the card for your coding tool (VS Code, Cursor, Claude Code, GitHub Copilot CLI, or Codex CLI).

Fiddler Everywhere automatically generates the API key, writes the correct configuration file for the selected tool, and marks it as **Configured**. No manual editing of configuration files is required.

### Try a Suggested Prompt

After configuring a client, use the **Try it now** section of **Settings** > **MCP Server** > **Coding agent** to try the Fiddler MCP server:

1. Keep Fiddler Everywhere running and the MCP server enabled. For prompts that analyze existing sessions, capture some traffic first.
2. Select **Open in** next to a suggested prompt. If you have configured multiple clients, choose the client to use.
3. Switch to the client and follow its instructions to send the prompt, trust the MCP server, and approve tool calls when requested. In Cursor and Claude Code, press **Enter** to send the prompt. VS Code opens in a new window.

![Suggested MCP prompts and skill installation in Fiddler Everywhere settings](./images/mcp-prompt-suggestions.png)

The suggested prompts cover traffic anomalies, failed requests, slow API calls, and potentially exposed secrets or personal data. The last three work best when traffic has already been captured. Results depend on the captured sessions and the model; review the assistant's findings before acting on them.

Use the copy button next to a prompt to paste it into a client yourself. If Fiddler cannot open the selected client, it attempts to copy the prompt to the clipboard instead. On Linux, prompts for GitHub Copilot CLI and Codex CLI are copied for you to paste into a terminal.

>important Captured traffic can contain sensitive information. Review the data shared with your coding assistant and the [MCP output sanitization](#mcp-output-sanitization) settings.

### Install the Fiddler MCP Skill

The **Fiddler MCP skill** card in **Settings** > **MCP Server** > **Coding agent** installs the `fiddler-traffic-debugging` skill for configured clients:

1. Configure at least one client and select **Install skill**.
2. Review the client locations in the confirmation dialog and confirm the installation. Fiddler downloads the skill from GitHub and installs it for the eligible configured clients.
3. Restart your coding agent to load the skill. Ask it to analyze captured traffic or use one of the suggested prompts.

The card shows **Installed** when the skill is installed for all configured clients, or **Update skill** when a Fiddler-managed installation can be updated. Existing unmanaged skills are left unchanged. If a location conflicts with an existing item or automatic installation is unavailable, Fiddler skips that location; use **View on GitHub** to access the skill and install it manually. See [Agent Skills](slug://fiddler-agent-skills) for more information.

### Manual Configuration

To configure the MCP server manually, go to **Settings** > **MCP Server** and select the **Manual setup** tab. Use the generic settings below or follow the per-tool instructions:

The generic settings for the Fiddler Everywhere MCP server are:

* **Server name handle**: `#fiddler` (default value - can be customized through **Settings** > **MCP Server** > **Manual setup**)
* **Server type**: `http`
* **Server URL**: `http://localhost:8868/mcp` (default value - the port can be customized through **Settings** > **MCP Server** > **Manual setup**)
* **Authorization**: A generated unique API key to be placed as an `Authorization` header.

### Codex CLI

To configure the Fiddler Everywhere MCP server in Codex CLI, add the following entry to `~/.codex/config.toml`:

```toml
[mcp_servers.fiddler]
enabled = true
url = "http://localhost:8868/mcp"

[mcp_servers.fiddler.http_headers]
Authorization = "ApiKey FIDDLER_API_KEY_HERE"
```

Replace `FIDDLER_API_KEY_HERE` with the API key generated in **Settings** > **MCP Server** > **Manual setup**. Keep the configuration file private because it contains the API key in plaintext.

### GitHub Copilot in Visual Studio Code

To enable the Fiddler Everywhere MCP server for GitHub Copilot in Visual Studio Code, follow these steps:

1. Start the Fiddler Everywhere application.
2. Go to **Settings** > **MCP Server > Manual Setup** and complete the following:
    * Set the MCP server port (default value is `8868`).
    * Generate a unique API Key.
    * Copy the generated JSON configuration from the **VSCode** tab.
3. Open your Visual Studio Code workspace and complete the following:
    * Create a `.vscode/mcp.json` file in your workspace.
    * Paste the copied Fiddler Everywhere MCP configuration. Ensure that the JSON is properly formatted and that the Fiddler MCP server is within the `servers` property.

    _example mcp.json file in VSCode with Fiddler Everywhere MCP server_
    ```JSON
    {
        "servers": {
            "fiddler": {
                "type": "http",
                "url": "http://localhost:8868/mcp",
                "headers": {
                    "Authorization": "ApiKey FIDDLER_API_KEY_HERE"
                }
            }
        }
    }
    ```
    Replace `FIDDLER_API_KEY_HERE` with the API key generated in step 2.
4. Add `.vscode/mcp.json` to your `.gitignore` to avoid committing the API key to source control.
5. Start the Fiddler Everywhere MCP server in Visual Studio Code.

### Cursor

To enable the Fiddler Everywhere MCP server in Cursor, follow these steps:

1. Start the Fiddler Everywhere application.
2. Go to **Settings** > **MCP Server** > **Manual setup** and complete the following:
    * Set the MCP server port (default value is `8868`).
    * Generate a unique API Key.
    * Copy the generated JSON configuration from the **Cursor** tab.
3. Open your Cursor workspace and complete the following:
    * Create a `.cursor/mcp.json` file in your workspace.
    * Paste the copied Fiddler Everywhere MCP configuration. Ensure that the JSON is properly formatted and that the Fiddler MCP server is within the `mcpServers` property.

     _example mcp.json file in Cursor with Fiddler Everywhere MCP server_
    ```JSON
    {
        "mcpServers": {
            "fiddler": {
            "url": "http://localhost:8868/mcp",
                "headers": {
                    "Authorization": "ApiKey FIDDLER_API_KEY_HERE"
                }
            }
        }
    }
    ```
4. Start the Fiddler Everywhere MCP server in Cursor.

### Claude Code

To enable the Fiddler Everywhere MCP server in Claude Code, follow these steps:

1. Start the Fiddler Everywhere application.
2. Go to **Settings** > **MCP Server** > **Manual setup** and complete the following:
    * Set the MCP server port (default value is `8868`).
    * Generate a unique API Key.
3. In your project directory, create an `.mcp.json` file with the following configuration:

    _example .mcp.json file for Claude Code with Fiddler Everywhere MCP server_
    ```JSON
    {
        "mcpServers": {
            "fiddler": {
                "type": "http",
                "url": "http://localhost:8868/mcp",
                "headers": {
                    "Authorization": "ApiKey FIDDLER_API_KEY_HERE"
                }
            }
        }
    }
    ```
    Replace `FIDDLER_API_KEY_HERE` with the API key generated in step 2.
4. Add `.mcp.json` to your `.gitignore` to avoid committing the API key to source control.
5. Start Claude Code from your project directory. The Fiddler MCP server will be available automatically.

Alternatively, you can register the server via the CLI: 

```sh
claude mcp add --transport http fiddler http://localhost:8868/mcp -H "Authorization: ApiKey FIDDLER_API_KEY_HERE"
```

### Claude Desktop

To enable the Fiddler Everywhere MCP server in Claude Desktop, follow these steps:

1. Start the Fiddler Everywhere application.
2. Go to **Settings** > **MCP Server** > **Manual setup** and complete the following:
    * Set the MCP server port (default value is `8868`).
    * Generate a unique API Key.
3. Open the Claude Desktop configuration file for your operating system:
    * **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
    * **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
4. Add the Fiddler Everywhere MCP server entry to the `mcpServers` object. Create the file if it does not exist.

    _example claude_desktop_config.json file with Fiddler Everywhere MCP server_
    ```JSON
    {
        "mcpServers": {
            "fiddler": {
                "type": "http",
                "url": "http://localhost:8868/mcp",
                "headers": {
                    "Authorization": "ApiKey FIDDLER_API_KEY_HERE"
                }
            }
        }
    }
    ```
    Replace `FIDDLER_API_KEY_HERE` with the API key generated in step 2.
5. Restart Claude Desktop to apply the configuration.

### GitHub Copilot CLI

To enable the Fiddler Everywhere MCP server in GitHub Copilot CLI, follow these steps:

1. Start the Fiddler Everywhere application.
2. Go to **Settings** > **MCP Server** > **Manual setup** and complete the following:
    * Set the MCP server port (default value is `8868`).
    * Generate a unique API Key.
3. Open or create the GitHub Copilot CLI MCP configuration file at `~/.copilot/mcp-config.json`.
4. Add the Fiddler Everywhere MCP server entry to the `mcpServers` object.

    _example mcp-config.json for GitHub Copilot CLI with Fiddler Everywhere MCP server_
    ```JSON
    {
        "mcpServers": {
            "fiddler": {
                "type": "http",
                "url": "http://localhost:8868/mcp",
                "headers": {
                    "Authorization": "ApiKey FIDDLER_API_KEY_HERE"
                },
                "tools": [
                    "*"
                ]
            }
        }
    }
    ```
    Replace `FIDDLER_API_KEY_HERE` with the API key generated in step 2.

>important The `"tools": ["*"]` property is required for GitHub Copilot CLI — omitting it disables all MCP tools.

>important The configuration file `~/.copilot/mcp-config.json` is a global user-level file stored outside any repository. Keep it private and do not share or commit it, as it contains your API key in plaintext.

## Usage

To use the Fiddler Everywhere MCP server:

1. Start the Fiddler Everywhere application.
2. Configure the MCP server in your IDE:
    * [GitHub Copilot in Visual Studio Code](#github-copilot-in-visual-studio-code)
    * [GitHub Copilot CLI](#github-copilot-cli)
    * [Codex CLI](#codex-cli)
    * [Cursor](#cursor)
    * [Claude Code](#claude-code)
    * [Claude Desktop](#claude-desktop)
    * Or any other compatible tool that supports MCP servers.
3. Enable the **agent mode** in your IDE.
4. If your client supports MCP server mentions, start your prompt with `#fiddler` (or `#` followed by your custom server name, if configured).

The MCP server will provide context from your captured HTTPS traffic to enhance your MCP-assisted development workflow.

### MCP Client Compatibility and Confirmation Prompts

The Fiddler MCP server supports both current and legacy MCP clients through the same `http://localhost:8868/mcp` endpoint. Updating Fiddler does not require you to change the server URL or your client configuration.

When an MCP client supports interactive prompts, Fiddler can pause a tool call and ask for required input. The client then displays the prompt and resumes the same operation after you respond. If a tool needs multiple confirmations, Fiddler delays sensitive or destructive changes until the entire prompt sequence is complete.

Confirmations can be required before Fiddler clears sessions or rules, deletes sessions, changes an existing capture filter, enables capture or reverse proxy functionality, trusts the root certificate, or returns unsanitized traffic. Review each prompt before accepting it:

- Accept the prompt to continue the operation.
- Decline or cancel the prompt to prevent the requested change. Destructive or sensitive operations, such as clearing or deleting sessions, changing an existing capture filter, or returning traffic with sanitization disabled, are stopped. For an optional setup prompt, the tool can continue without applying that optional change.
- Respond before the prompt expires. Timeouts stop protected operations, and the MCP client reports an error.

Prompt responses apply only to the original tool call and are single-use. If the tool arguments or relevant Fiddler state changes, start the tool again so that Fiddler can request fresh confirmation.

Clients without interactive prompt support use the available non-interactive behavior. An operation that requires user input cannot run through such a client and directs you to complete the action in Fiddler Everywhere instead. Current multi-round MCP clients cannot submit passwords for password-protected snapshot operations; use the corresponding Fiddler interface to complete those operations.

>important The results and quality of outputs from the Fiddler Everywhere MCP server may vary depending on the prompt formulation and the specific language model being used. Different models have varying capabilities, and prompt quality significantly impacts the accuracy and relevance of generated responses.

>tip You can jump start your MCP journey by exploring our [prompt library](slug://fiddler_ai_prompt_library) or check the [agent skills](slug://fiddler-agent-skills) that automate common setup and analysis tasks.

### Supported Capturing Modes

The Fiddler Everywhere MCP server supports the following capturing modes:

- [Browser capturing mode](slug://capture-browser-traffic)
- [Terminal capturing mode](slug://capture-terminal-traffic)
- [Reverse proxy](slug://fiddler-reverse-proxy)
- [Network capturing mode](slug://capture-network-traffic) through `capture_all_traffic` for general capture or `capture_application` for process-scoped capture on Windows and macOS. Use `stop_network_capture` to stop either type of network capture. This mode is not supported on Linux; use terminal capturing mode instead.

## Available MCP Tools

The Fiddler Everywhere MCP server exposes the following tools. These tools can be invoked by your coding assistant (using `#fiddler` or your configured server name) to interact programmatically with the Fiddler Everywhere application.

### Authentication and Status

| Tool | Description |
|:-----|:------------|
| `get_status` | Gets the current status of Fiddler, including `IsUserLoggedIn`, `IsRootCertificateTrusted`, number of Browser and Terminal instances running, reverse proxy status and configured ports, `IsSystemProxyEnabled`, `IsNetworkCaptureEnabled`, and the number of captured and visible sessions. Useful as a health check before issuing other commands. |
| `is_user_logged_in` | Indicates whether Fiddler is currently authenticated. |
| `initiate_login` | Performs login to Fiddler. Opens a new Chrome window for authentication. Use this when `is_user_logged_in` reports that the user is not authenticated. |
| `open_trust_root_certificate_dialog` | Opens the system trust root certificate dialog. Required for HTTPS traffic interception. |

### Traffic Capture

| Tool | Description |
|:-----|:------------|
| `start_capture_with_browser` | Opens a fresh Chrome-based browser instance with Fiddler proxy settings applied. |
| `start_capture_with_terminal` | Starts a new terminal with Fiddler proxy settings applied. |
| `capture_application` | Starts network-level traffic capture scoped to a specific application on Windows and macOS. Requires a process name or PID; the MCP client must supply it. Can be invoked as a natural-language prompt (`#fiddler capture traffic from my app`) or as a slash command (`/mcp.fiddler.capture-application`). If the network capture extension is not yet installed and enabled, the tool guides the user through the prerequisite setup flow, including the admin rights requirement and system-level extension approval. Not supported on Linux; use `start_capture_with_terminal` there. |
| `capture_all_traffic` | Starts network-level traffic capture on Windows and macOS without a process filter or a new instrumented terminal/browser. Clears any existing process filter, subject to organization policies, and captures traffic matching the effective network capture rules. Requires at least one enabled network capture rule. No parameters required. |
| `stop_network_capture` | Stops network capture started through either `capture_all_traffic` or `capture_application` and waits for the network extension to confirm that capture has stopped. Available on Windows and macOS. No parameters required. |

### Capturing All Traffic (`capture_all_traffic`)

Use `capture_all_traffic` to record traffic from applications already running on your machine without leaving your MCP client to open an instrumented terminal or browser. The tool starts Fiddler's local proxy listener if it is not already running.

The tool clears the existing process name or PID filter. If your MCP client supports confirmation prompts, it asks for approval before clearing a filter. Declining, cancelling, or not answering within the prompt timeout preserves the filter and leaves capture unchanged. Otherwise, the filter is cleared and the tool includes a notification in its result.

>important "All traffic" means outgoing TCP traffic matching the effective [network capture rules](slug://capture-network-traffic#modify-network-capture-rules), without a process filter. The tool does not enable every port or bypass organization policies. Enable at least one rule in **Network Capture Settings** before calling it. Policies that disable network capture or enforce a process filter can prevent capture-all from starting.

**Example prompts**

```txt
#fiddler Start capturing all network traffic on this machine
```

```txt
/mcp.fiddler.capture-all-traffic
```

Once the tool confirms capture has started, reproduce the issue in your existing application, then use `stop_network_capture` to end the recording.

### Capturing Application Traffic (`capture_application`)

The `capture_application` tool enables a streamlined, in-chat traffic capture workflow on Windows and macOS. Instead of leaving the IDE or CLI to configure a reverse proxy or manually start a capturing session, developers can ask their coding assistant to start capturing their app's traffic and the MCP handles the rest.

The tool requires the target process name or PID as the `processNameOrPid` parameter. The MCP client must provide this value; the tool does not automatically detect the process from the active IDE or CLI context.

Provide a process name or numeric PID. Multi-word process names must be wrapped in quotes. On Windows, include the `.exe` extension in process names (for example, `chrome.exe`). When invoking the tool as a slash command (`/mcp.fiddler.capture-application`), enter the process name or PID when prompted.

**Example prompts**

```
#fiddler capture traffic from my app
```

```
/mcp.fiddler.capture-application my-process-name
```

```
/mcp.fiddler.capture-application 14732
```

### Network Capture Setup and Confirmation

#### Prerequisite: Network Capture Enablement

Both `capture_all_traffic` and `capture_application` rely on the [network capturing mode](slug://capture-network-traffic), which is available on Windows and macOS and requires a system-level network extension (macOS) or kernel driver (Windows) to be installed and enabled. Both tools reuse the same setup flow:

- **Administrator privileges are required for initial installation and enablement.** If the MCP client supports confirmation prompts, the tool asks for consent before initiating the system setup.
- **Extension installation approval is required.** The user must accept the system-level prompt to install the network capture extension.
- **The Fiddler root certificate must be trusted** to decrypt HTTPS traffic. Both tools check certificate trust and guide the user through trusting it when needed.

**Enablement flow (triggered automatically from the MCP)**

1. Invoke `capture_all_traffic` or `capture_application`.
2. When capture is off, the MCP asks for consent to the administrator-rights requirement if the client supports confirmation prompts. Otherwise, it includes an administrator-rights notice in the tool result.
3. The tool checks root certificate trust and the existing session count, prompting as needed.
4. Organization policies are checked again after the prompts. The tool applies the effective capture rules and starts Fiddler's local proxy listener if needed.
5. Approve any required system installation or extension-enablement prompts. The tool waits up to 30 seconds for the extension to confirm it is connected before reporting success.

>important If you cannot approve the required system setup with administrator privileges, network capture cannot start. Complete any pending system approval before retrying the tool.

#### Confirmation and Errors

The start tools report an error if the extension reports a status other than connected, does not initialize, or does not confirm activation within 30 seconds. Saved capture settings are not proof that the extension is running: after a failed or timed-out request, check capture status in Fiddler Everywhere before retrying, especially if system approval is still pending.

Network capture calls are serialized to prevent overlapping MCP operations. Automatic network capture activation is suppressed while a tool runs.

Both `capture_all_traffic` and `stop_network_capture` report an error if the Fiddler desktop shell is disconnected. On Linux, they report that network capture is not available and direct you to `StartCaptureWithTerminal` (the `start_capture_with_terminal` MCP tool).

The tools do not change system proxy settings. The native extension disables the system proxy itself when network capture activates; stopping network capture does not re-enable system capturing.

### Stopping Network Capture (`stop_network_capture`)

Use `stop_network_capture` to stop all network capture through the native extension, whether it was started for all processes or for a specific application.

```txt
#fiddler Stop network capture
```

```txt
/mcp.fiddler.stop-network-capture
```

The tool saves the capture-enabled setting as off and always asks the extension to stop, even if the saved setting already says capture is disabled. It waits up to 30 seconds for confirmation and reports an error if the extension reports failure or times out. After a timeout, capture may still be active even though the saved setting is off; check capture status in Fiddler Everywhere before retrying. If saving the setting fails, the tool still attempts to stop the extension and reports the save failure.

This tool stops network capture only, not other capturing modes.

### Session Management

The session management tools support both the **Live Traffic** grid and the **Agent Calls** section through a required `sessionsSource` parameter. The parameter accepts two values: `LiveTraffic` and `AgentCalls`. Use `LiveTraffic` for real-time captured HTTP/HTTPS traffic. Use `AgentCalls` for LLM agent API calls. When prompting your coding assistant, explicitly specify which sessions source to target so that the `sessionsSource` parameter is set correctly.

>tip Sessions from the **Agent Calls** section can also be inspected visually through the [**Agent Inspector**](slug://inspector-types#agent-inspector) tab in the Fiddler Everywhere UI. The Agent Inspector surfaces cost, latency, messages, tool calls, and model configuration in a structured view for each agent session.

| Tool | Description |
|:-----|:------------|
| `get_sessions` | Gets the sessions from the specified Fiddler sessions source. Active filters are applied if any. Use `LiveTraffic` for real-time captured HTTP/HTTPS traffic. Use `AgentCalls` for LLM agent API calls—each session also includes `isCached` status, the LLM model name, and a preview of the last user prompt. **Required parameter:** `sessionsSource`. |
| `get_sessions_count` | Gets the number of sessions in the specified Fiddler sessions source. **Required parameter:** `sessionsSource`. |
| `get_session_details` | Gets detailed information about a specific session in the specified Fiddler sessions source, including request and response headers, bodies, HTTP method, URL, status code, protocol, start time, duration, client and remote HTTP versions, TLS versions, and IP addresses. The session ID is the numeric value shown in the **ID** column of the traffic grid in Fiddler Everywhere. **Required parameters:** `sessionId` (integer) and `sessionsSource`. |
| `apply_filters` | Applies filters to the specified Fiddler sessions source. Selects only the sessions that match the specified criteria. Applying filters wipes all existing filters. To clear filters, call this tool with an empty filter collection. **Required parameters:** `filters` (object) and `sessionsSource`. |
| `clear_sessions` | Clears all sessions in the specified Fiddler sessions source. Agent calls are also HTTP traffic so they appear in both sources. With a prompt-capable client, declining, cancelling, or timing out of the confirmation leaves the sessions unchanged. **Required parameter:** `sessionsSource`. |

### Agent Cache

The Agent Cache tools provide programmatic control over the [Agent Cache](slug://agent-cache) functionality, allowing you to manage cached responses for model-provider endpoint sessions directly from your coding assistant. The data exposed by these tools is also surfaced visually in the [**Agent Inspector**](slug://inspector-types#agent-inspector) tab within the Fiddler Everywhere UI, where you can review cost savings, latency gains, messages, tool calls, and model configuration for each cached session.

| Tool | Description |
|:-----|:------------|
| `cache_agent_calls` | Enables or disables caching for a specific session in the **Agent Calls** section. Set `enableCache` to `true` to cache the session—future requests matching this session will be served from cache instead of hitting the server. Set `enableCache` to `false` to disable caching—the session remains in the Agent Calls section but stops serving cached responses. **Required parameters:** `sessionId` (integer) and `enableCache` (boolean). |
| `check_cache_status` | Checks whether a specific session in the **Agent Calls** section is currently cached. Returns the cache status for the requested session. **Required parameter:** `sessionId` (integer). |

### Rules

| Tool | Description |
|:-----|:------------|
| `create_rule` | Creates a rule to modify sessions in Fiddler. The rule is applied to all sessions that match the specified criteria. At least one condition must be specified. If the match criteria requires response data, it is matched after the server responds; otherwise before the request is sent. If an action updates response data (such as the status code), it executes after the response is received; other actions are applied before the request is sent. If an action is marked as final, no other actions are executed after it. Some actions are final even if not explicitly marked—`CloseGracefully`, `CloseNonGracefully`, `DoNotShow`, and `DoNotDecrypt`. These four do not require any additional parameters except for the type. Update actions need parameters: all require a `condition` and a `value`, and if the action updates a header, also a `key`. |
| `clear_rules` | Clears all rules created from the MCP server. With a prompt-capable client, declining, cancelling, or timing out of the confirmation leaves the rules unchanged. |

### Reverse Proxy

| Tool | Description |
|:-----|:------------|
| `add_reverse_proxy_port` | Adds a reverse proxy configuration to Fiddler to forward requests from a specific port to a remote host and intercept the traffic in between. If reverse proxy is disabled, a prompt-capable client asks for confirmation before enabling it. Useful for testing and debugging purposes. **Required parameters:** `clientPort` (integer — the local port to listen on) and `remoteHost` (string — the remote host to forward traffic to). |
| `remove_reverse_proxy_port` | Removes a reverse proxy configuration for a specific port from Fiddler. **Required parameter:** `clientPort` (integer). |
| `enable_reverse_proxy` | Enables the reverse proxy. |
| `disable_reverse_proxy` | Disables the reverse proxy. |

## MCP Output Sanitization

The Fiddler Everywhere application provides a sanitization tool that automatically removes sensitive data from the output passed to the MCP server. The data sanitization feature enables users to minimize the risk of disclosing specific information.

>important Even with the feature enabled, Fiddler will attempt to sanitize the captured traffic, but complete removal of sensitive data is not guaranteed. The user is responsible for verifying the output and preventing unintended disclosure.

By default, the sanitization is enabled for all data passing through the MCP server. You can control what type of data to sanitize or add more strict rules through the **Settings** > **Sanitization** section.

## MCP Access Policies

The Fiddler Everywhere application provides managed application policies through its Fiddler Everywhere Enterprise tier. The `DisableMCP` policy enables license administrators to completely restrict access to the Fiddler Everywhere MCP server for licensed users.

### Windows

IT teams managing Windows systems can apply app configuration keys using their preferred administrative tooling by setting values in the following registry path:

```txt
HKEY_CURRENT_USER\SOFTWARE\Policies\Progress\Fiddler Everywhere
```

| Key Name | Description | Value Type | Value Example |
|:---------|:------------|:-----------|:--------------|
| `DisableMCP` | Enables or disables the Fiddler Everywhere MCP server | DWORD-32 (hexadecimal) | `1` |

### macOS

IT teams managing macOS systems can apply app configuration using their preferred device management solution (such as Jamf, Intune, or similar) by setting the following keys:

| Key Name | Description | Value Type | Value Example |
|:---------|:------------|:-----------|:--------------|
| `DisableMCP` | Enables or disables the Fiddler Everywhere MCP server | integer | `1` |

For more information on using managed application configurations, refer to the [Managed Application Policies](slug://fe-restrict-policies) article.

## See Also

- [Fiddler Agent Skills](slug://fiddler-agent-skills)
- [Fiddler Prompt Library](slug://fiddler_ai_prompt_library)
- [Creating Custom Skills](slug://fiddler-creating-custom-skills)