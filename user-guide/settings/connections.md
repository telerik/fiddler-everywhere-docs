---
title: Connections
page_title: Connections - Settings | Fiddler Everywhere
description: "Learn how to use the Connections menu, change the default proxy port, and allow remote connections in the Fiddler Everywhere web-debugging HTTP-proxy client."
slug: connections-submenu
publish: true
position: 20
previous_url: /user-guide/settings/connections/allow-remote-connections
---

# Connections Menu

The **Connections** menu exposes options allowing granular control over proxy settings and remote connection.

- **Fiddler listens on port**&mdash;Defines the port that Fiddler Everywhere uses to listen for web traffic. The default port is **8866**.

- **Enable HTTP/2 support**&mdash;Enables or disables capture of traffic through the HTTP/2 protocol. Enabled by default.

    >tip [Learn more about the HTTP/2 support in Fiddler Everywhere here...](slug://capture-traffic-get-started#http-version-support)


- **Enable Automatic Authentication**&mdash; Enables or disables the automatic proxy authentication for protocols like Kerberos, Negotiate, and NTLM. With the option enabled, the Fiddler application tries to automatically obtain the proxy credentials as stored in the operating system credential management tool.

- **Enable Streaming Mode**&mdash;With **Streaming mode** enabled, the response is immediately returned to the client as they are downloaded. Modifying the Response body (through the **Rules**) is possible only when **Streaming mode** is disabled.

- **Allow remote devices to connect**&mdash;Controls whether inbound connections to Fiddler Everywhere are allowed. Enable this option to capture traffic from remote devices. Behind the scenes, the option opens (or closes) the Fiddler Everywhere port for inbound connections on the host machine.

- **Keep it ON after app restart**&mdash;With this option enabled, the **Allow remote devices to connect** persists for subsequent times the application starts.

- **Enable Fiddler CLI**&mdash;Controls whether Fiddler Everywhere accepts commands from the [`fiddler-cli` command-line tool](slug://fiddler-cli). Disabled by default. When the option is disabled, `launch` and application commands report `Fiddler CLI is currently disabled.`; help remains available. The option controls only the connection between the CLI and the application&mdash;it does not install the `fiddler-cli` command and does not change your `PATH`. The option is unavailable when your subscription tier doesn't include the Fiddler CLI or when your administrator has disabled it through the [`DisableCLI` policy](slug://fe-restrict-policies).

- **CLI Directory** (Windows and macOS)&mdash;Shows the folder that contains the `fiddler-cli` executable. Click the copy button to copy the folder, and then [add it to your `PATH`](slug://fiddler-cli#setting-up-the-cli-path) to run `fiddler-cli` from any terminal.
- **CLI Executable** (Linux)&mdash;Shows the full path to the `fiddler-cli` executable. Click the copy button to copy the path and run the command by its full path. In AppImage builds, the path is temporary and valid only while Fiddler Everywhere is running.

    <!-- TODO screenshot: Settings > Connections > Enable Fiddler CLI and CLI Directory/Executable -->

- **Bypass Fiddler for URLs that start with:**&mdash;Allows you to manually add addresses that the Fiddler Everywhere proxy will explicitly bypass.
    A common scenario for using this option is [setting up a VPN connection alongside Fiddler Everywhere](slug://configure-vpn-fiddler). You can separate the individual addresses with a comma, semicolon, new line, or white space. The option will set the bypass list in the related OS settings&mdash;for example, on Windows 10, that will be **Proxy Settings** > **Proxy** > **Manual Proxy** > **Use proxy server except for addresses...**. You can also quickly add domains while selecting a session from the Live Traffic grid and using the [context menu](slug://web-sessions-list#bypassing-the-proxy).

    Bypassing in Fiddler works in the following cases:

    - [System Capturing](slug://capture-traffic-get-started#system-capturing) **ON**
    - Both [System Capturing](slug://capture-traffic-get-started#system-capturing) and [Independent Browser Capturing](slug://capture-traffic-get-started#independent-browser-capturing) are **ON**
    - [System Capturing](slug://capture-traffic-get-started#system-capturing) **OFF** and [Independent Browser Capturing](slug://capture-traffic-get-started#independent-browser-capturing) **ON**
    - Capturing traffic from Android device with [System Capturing](slug://capture-traffic-get-started#system-capturing) **OFF** (shows only CONNECT tunnels for bypassed URLs)
    - Capturing traffic from iOS device with [System Capturing](slug://capture-traffic-get-started#system-capturing) **OFF** (shows only CONNECT tunnels for bypassed URLs)
    - Explicit browser manual proxy settings (to the Fiddler proxy address:port) with [System Capturing](slug://capture-traffic-get-started#system-capturing) **OFF**

    >tip (**macOS only**) Fiddler Everywhere automatically adds the following system endpoints to the macOS proxy bypass list: `*.apple.com, *.itunes.com, *mzstatic.com`. These system endpoints use certificate pinning (meaning they will not trust third-party certificates like the Fiddler certificate at all). If not explicitly bypassed, some services (that depend on them) can manifest side effects or not work at all.

![default Connections settings](./images/settings-connections.png)

### Streaming Mode

By default, Fiddler Everywhere uses the buffering mode, which means that the responses are collected before any part is sent to the client. Buffering alters the responses&mdash;for example, an image will not download until the containing page download is complete. With the streaming mode, the server responses are immediately returned to the client as it is downloaded. In streaming mode, tampering with the response body is not possible.

The streaming mode is helpful for low-level network timing scenarios&mdash;for example, by design, some browsers will parse partially downloaded HTML, which will start the download of external resources in parallel before the remote server has finished delivering the content. The streaming mode is also helpful if a site offers audio or video streams, as Fiddler Everywhere cannot buffer such constant streams.

![Buffering mode vs. Streaming Mode](./images/websessions-toolbar-streaming-mode.png)

To toggle between the buffering and the streaming mode, click the **Stream** button.