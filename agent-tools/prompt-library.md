---
title: Prompt Library
page_title: Fiddler Everywhere Prompt Library – MCP Prompts for HTTP Traffic Analysis
description: "Explore prompt examples for using the Fiddler Everywhere MCP server to capture, inspect, and analyze HTTP traffic and agent calls."
slug: fiddler_ai_prompt_library
position: 10
previous_url: /mcp-server/prompt-library
---

# Fiddler Everywhere Prompt Library

Use these examples with the Fiddler Everywhere [MCP server](slug://fiddler-mcp-server) to capture and analyze HTTP traffic, investigate agent calls, and manage Fiddler from a coding assistant.

## Before You Begin

1. Start Fiddler Everywhere and [configure its MCP server](slug://fiddler-mcp-server#installation) for your coding tool.
2. Start an agent session and verify that the Fiddler tools are available. Some clients also expose tools as slash commands, but command names and invocation vary by client.
3. Copy a prompt below and replace placeholders such as `{domain}` and `{sessionId}`. The examples use `#fiddler` where the client supports server mentions; otherwise, name Fiddler in the request or select its tools in your client.

### Choose a Sessions Source

Specify the source when asking about sessions or filters. The MCP session tools require a `sessionsSource` parameter:

| Source | Use for |
|:-------|:--------|
| `LiveTraffic` | Captured HTTP/HTTPS sessions in the **Live Traffic** grid. |
| `AgentCalls` | LLM agent sessions in **Agent Calls**, including model, cache status, and prompt preview. |

Agent calls are also HTTP traffic and may appear in both sources. A session ID is the numeric ID shown in the corresponding Fiddler grid. Active filters affect the sessions returned, so check the filters before drawing conclusions. Session details can contain request and response headers and bodies; review sanitization settings before sending them to an assistant. For the available tools and their parameters, see [Available MCP Tools](slug://fiddler-mcp-server#available-mcp-tools).

>important Model responses may be incomplete or inaccurate. Review and test generated conclusions and code. MCP output sanitization helps protect sensitive data but does not guarantee its removal; review the data before sharing it with a model.

>warning Clearing sessions, replacing filters, changing rules, or modifying proxy and cache settings affects Fiddler. Confirm the target and preserve any data you need before running these operations.

## Custom Prompts

Ask your assistant to use Fiddler's tools for the task. The following examples are starting points; adapt the source and scope to your capture.

### Capture and Session Management

Start a capture or manage the **Live Traffic** sessions:

```txt
#fiddler Check Fiddler's status and report capture settings that are available. If HTTPS readiness cannot be determined, say what I need to check.
```

```txt
#fiddler Start capturing HTTP traffic in Fiddler using Chrome
```

```txt
#fiddler Start capturing HTTP traffic in Fiddler using a Terminal
```

On Windows and macOS, capture traffic from existing applications without opening an instrumented terminal or browser. Capture-all uses the enabled network capture rules and requires at least one rule; see [Capturing All Traffic](slug://fiddler-mcp-server#capturing-all-traffic-capture_all_traffic).

```txt
#fiddler Start capturing all network traffic on this machine
```

Use this prompt to stop network capture started for all traffic or a specific process. It does not stop other capturing modes.

```txt
#fiddler Stop network capture
```

On Windows and macOS, you can also capture a specific process. Replace `{processNameOrPid}` with a process name or PID. On Windows, include `.exe` in process names. Network capture requires administrator rights and approval of the network extension; see [Network Capturing Mode](slug://capture-network-traffic). On Linux, use terminal capturing instead.

```txt
#fiddler Capture traffic from {processNameOrPid}
```

```txt
#fiddler Add a reverse proxy, listening on {clientPort} and forwarding traffic to {remoteHost}
```

```txt
#fiddler Disable the reverse proxy
```

```txt
#fiddler Filter Live Traffic sessions to URLs containing localhost
```

```txt
#fiddler Filter Live Traffic sessions to URLs containing {keyword}
```

```txt
#fiddler Show the filtered Live Traffic sessions
```

```txt
#fiddler Clear the Live Traffic filters
```

```txt
#fiddler Clear all Live Traffic sessions
```

Applying a filter replaces existing filters for the selected source. Clearing sessions removes them from the selected source; agent calls can also appear in Live Traffic.

### Agent Cache

Manage cached sessions in **Agent Calls**. Enabling caching can cause future matching requests to use a cached response instead of reaching the server. Cache information is also available in the Fiddler Everywhere UI through the [**Agent Inspector**](slug://inspector-types#agent-inspector) tab:

```txt
#fiddler Show me all sessions in the Agent Calls section
```

```txt
#fiddler How many sessions are currently in the Agent Calls section?
```

```txt
#fiddler Get detailed information about session {sessionId} in the Agent Calls section
```

```txt
#fiddler Enable caching for session {sessionId} in the Agent Calls section
```

```txt
#fiddler Disable caching for session {sessionId} in the Agent Calls section
```

```txt
#fiddler Check the cache status of session {sessionId} in the Agent Calls section
```

```txt
#fiddler Clear all sessions in the Agent Calls section
```

```txt
#fiddler Show me all cached sessions in the Agent Calls section
```

```txt
#fiddler Which model was used for session {sessionId} in the Agent Calls section?
```

### Traffic Analysis

Analyze captured HTTP traffic to understand application behavior and identify issues:

```txt
#fiddler Analyze the captured Live Traffic sessions
```

```txt
#fiddler Analyze Live Traffic session {sessionId}
```

```txt
#fiddler Summarize the API calls to {domain} in Live Traffic
```

```txt
#fiddler Show failed requests (status codes 4xx and 5xx) in Live Traffic
```

```txt
#fiddler List Live Traffic sessions with response times greater than 2 seconds
```

```txt
#fiddler Extract all unique domains from Live Traffic
```

### Security Analysis

Look for possible security issues in **Live Traffic**. Findings are based on the data available to the assistant, which may be sanitized or incomplete.

```txt
#fiddler Check the filtered Live Traffic sessions for signs of sanitized data
```

```txt
#fiddler Analyze Live Traffic for possible sensitive data exposure without displaying secret values
```

```txt
#fiddler Analyze Live Traffic and suggest security improvements
```

```txt
#fiddler Check for insecure HTTP connections in Live Traffic
```

```txt
#fiddler Identify Live Traffic sessions with weak or missing security headers
```

```txt
#fiddler Identify Live Traffic sessions that may contain authentication tokens or API keys without displaying their values
```

### Performance Analysis

Use **Live Traffic** to investigate timing and resource usage. Limit conclusions to data available in the captured sessions.

```txt
#fiddler Analyze Live Traffic and suggest performance optimizations
```

```txt
#fiddler Extract statistical data and timings from Live Traffic related to {domain}
```

```txt
#fiddler Identify the slowest API endpoints in Live Traffic
```

```txt
#fiddler Identify Live Traffic sessions with response bodies over 1 MB, if size information is available
```

```txt
#fiddler Analyze HTTP caching in Live Traffic
```

```txt
#fiddler Estimate the transferred data in Live Traffic using available session sizes, and explain any limitations
```

### Rules and Automation

Create and manage rules to modify traffic behavior:

```txt
#fiddler Create a rule to match all sessions from {domain} and replace "{oldText}" with "{newText}" in the response bodies
```

```txt
#fiddler Delete all rules created from the MCP
```

```txt
#fiddler Create a rule to add a custom header "X-Debug-Mode: true" to all requests to {domain}
```

### Comprehensive Reporting

Generate reports from **Live Traffic**, stating any limits in the captured data:

```txt
#fiddler Analyze Live Traffic for {domain} and report observed technologies, security findings, and possible performance improvements
```

```txt
#fiddler Draft API documentation based on Live Traffic calls to {domain}; identify any gaps in the captured data
```

```txt
#fiddler Report potential security issues observed in Live Traffic for {domain}
```

```txt
#fiddler Summarize Live Traffic response times and available payload sizes, and suggest optimizations
```

### Debugging and Troubleshooting

Use these prompts to diagnose and resolve issues:

```txt
#fiddler Use Live Traffic to help debug why my application can't connect to {endpoint}
```

```txt
#fiddler Explain any CORS errors visible in Live Traffic
```

```txt
#fiddler Show the request and response for Live Traffic session {sessionId}
```

```txt
#fiddler Compare the headers of Live Traffic sessions {sessionId1} and {sessionId2}
```

```txt
#fiddler Find redirect chains visible in Live Traffic
```

### Data Extraction

Extract information available in **Live Traffic** for further analysis:

```txt
#fiddler Summarize GraphQL queries visible in Live Traffic
```

```txt
#fiddler Summarize POST request bodies in Live Traffic for {domain} without displaying sensitive values
```

```txt
#fiddler Summarize JSON responses from captured API calls in Live Traffic
```

## Advanced Workflows

These prompts combine session listing with targeted inspection. Replace the placeholders with values from your capture. They ask the assistant to work within the currently visible sessions without changing filters, rules, or cache settings.

### Compare a Successful and a Failed Request

Capture both requests, then use their Live Traffic IDs:

```txt
#fiddler Compare Live Traffic sessions {successfulSessionId} and {failedSessionId}.
Inspect their request and response details. Summarize differences in method, path,
query parameter names, status, relevant headers, and response body structure without
revealing sensitive values. Cite each session ID. Suggest possible explanations for
the failure, distinguish observations from hypotheses, and list the next checks.
Do not change filters or rules.
```

Different request parameters or bodies may explain a difference, but the capture alone might not establish the cause. Never assume that a missing request proves that the application did not send one.

### Investigate a CORS Failure

Reproduce the issue in the browser with capture enabled. Provide the application's origin and endpoint:

```txt
#fiddler Investigate a possible CORS failure for {endpoint} from {origin} in
Live Traffic. Find the relevant OPTIONS preflight and subsequent request, if
captured. Inspect their status codes and CORS request and response headers;
compare the allowed origin, methods, headers, and credentials with the request.
Cite session IDs and explain missing evidence or conflicting headers. Do not
display credentials or change filters or rules.
```

A captured response does not by itself establish what the browser blocked; use the browser console to confirm the client-side error.

### Find Slow or Failing API Calls

```txt
#fiddler Review the currently visible Live Traffic sessions for {domain}.
Group requests by method and path, summarize observed status codes, and identify
failed or slow requests. For the slowest available examples, report session IDs,
durations, and response sizes only when meaningful values are available. Inspect
details for up to {number} relevant sessions and suggest next checks. Identify
missing or ambiguous measurements, the capture scope, and any limits on the
conclusions. Do not change filters or rules.
```

Missing or negative durations and unavailable sizes should not be treated as valid measurements. For zero sizes, distinguish confirmed empty bodies from missing or placeholder measurements. Captured session timings are not necessarily representative benchmarks, and the session list may not include all application traffic.

### Inspect Agent Calls and Plan a Cache Test

Capture a call to a supported model endpoint first. This example examines the existing capture and proposes a test without enabling caching:

```txt
#fiddler List the currently visible Agent Calls sessions and summarize their
session IDs, models, and cache status without quoting prompt previews. Inspect
session {sessionId} in Agent Calls and check its cache status. Without displaying
prompts, credentials, or response contents, describe how to test replay for this
session and how to verify the result in Live Traffic. Do not enable or disable
caching, change filters, or clear sessions.
```

To run the test, review the captured response first, then explicitly enable caching for the chosen session and repeat the request. Cached follow-up requests appear in **Live Traffic**, not as new entries in **Agent Calls**. Disable caching when you want requests to reach the provider again. See [Agent Cache](slug://agent-cache) for matching and other limitations.

## Tips for Creating Effective Custom Prompts

When crafting your own custom prompts, consider these best practices:

- **Be specific**: Include domain names, session IDs, or specific criteria to narrow down the analysis.
- **Choose the source**: Specify Live Traffic or Agent Calls for session and filter operations.
- **Use filters**: Narrow complex analysis, remembering that applying filters replaces the selected source's existing filters.
- **Combine operations**: Ask for multiple related tasks in a single prompt (for example, "analyze and create a report").
- **Use context**: Reference previous prompts or analyses to build on earlier work.
- **Request evidence**: Ask for session IDs, observed fields, missing data, and a distinction between facts and hypotheses.
- **Iterate**: Start with broad questions and refine based on the results.

## See Also

* [Fiddler Everywhere MCP Server Overview](slug://fiddler-mcp-server)
* [Agent Skills](slug://fiddler-agent-skills)
* [Security Highlights](slug://fe-security-highlights)
* [Data Sanitization](slug://fe-sanitization)