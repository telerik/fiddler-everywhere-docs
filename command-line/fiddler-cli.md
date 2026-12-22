---
title: Fiddler CLI
page_title: Fiddler CLI - Command Line | Fiddler Everywhere
description: "Control Fiddler Everywhere from a terminal with the bundled fiddler-cli command. Launch the application, manage captures, snapshots, and rules, and run custom commands."
slug: fiddler-cli
publish: true
position: 1
---

# Fiddler CLI

The **Fiddler CLI** lets you control Fiddler Everywhere from a terminal through the bundled `fiddler-cli` command. Use it to automate repetitive tasks or to drive Fiddler Everywhere from scripts on your machine. With `fiddler-cli`, you can:

- Start and stop traffic capturing.
- Launch and exit Fiddler Everywhere.
- Show, hide, and query the status of the Fiddler Everywhere application.
- Save snapshots, clear live sessions, or export them to a SAZ file.
- Import and export rules.
- Pause matching requests and responses with breakpoints, and resume them.
- Apply temporary URL replacements and host overrides.
- Run custom commands that you implement in a [C# script](slug://fiddler-script-cli-commands).

All commands use the following syntax:

```sh
fiddler-cli <command> [arguments]
```

The command names follow the Fiddler Classic shorthand syntax&mdash;for example, `bpu`, `bpafter`, `urlreplace`, and `go`. For the full list of commands, see the [Fiddler CLI Command Reference](slug://fiddler-cli-commands).

To start using the Fiddler CLI, complete the following steps:

1. [Enable the Fiddler CLI](#enabling-the-fiddler-cli) in the Fiddler Everywhere settings. The CLI is disabled by default.
1. [Set up the CLI path](#setting-up-the-cli-path) for your operating system, so that your terminal can find the `fiddler-cli` command.
1. [Run a command](#running-commands).

## Prerequisites

To use the Fiddler CLI, you need:

- Fiddler Everywhere installed on Windows, macOS, or Linux (AppImage). The CLI is bundled with the application and is self-contained, so you don't need to install a separate .NET runtime.
- A Fiddler Everywhere **Pro** or **Enterprise** subscription tier.
- A signed-in Fiddler account with a valid license for most commands. For details, see [Restrictions](#restrictions).

## Enabling the Fiddler CLI

The Fiddler CLI is **disabled by default**. To enable it:

1. In Fiddler Everywhere, open **Settings** > **Connections**.
1. Select the **Enable Fiddler CLI** checkbox.
1. Click **Save**.

<!-- TODO screenshot: Settings > Connections > Enable Fiddler CLI and the CLI Directory (Windows and macOS) / CLI Executable (Linux) field -->

The option controls only whether Fiddler Everywhere accepts commands from `fiddler-cli`. It doesn't install the command and doesn't change your `PATH`. Fiddler Everywhere never modifies the `PATH` environment variable for you&mdash;you set it up yourself, as described in the next section.

When the option is disabled, `launch` and application commands print `Fiddler CLI is currently disabled.` and return exit code `1`. Help is available without enabling the CLI or starting Fiddler Everywhere.

>tip The checkbox is unavailable when your subscription tier doesn't include the Fiddler CLI or when your administrator has disabled the CLI through the [`DisableCLI` policy](slug://fe-restrict-policies).

## Setting Up the CLI Path

Fiddler Everywhere doesn't register the `fiddler-cli` command on your `PATH` during installation. To run the command, use one of the following approaches:

- **Run the executable by its full path**&mdash;Works immediately and requires no configuration.
- **Add the executable's folder to the `PATH` environment variable**&mdash;Lets you run `fiddler-cli` from any terminal and any folder.

### Copying the CLI Path

Fiddler Everywhere shows the location of the CLI in the settings. On Windows and macOS, the field is named **CLI Directory** and contains the folder of the executable. On Linux, the field is named **CLI Executable** and contains the full path to the executable.

1. Open **Settings** > **Connections**.
1. Find the **CLI Directory** (Windows and macOS) or **CLI Executable** (Linux) field below the **Enable Fiddler CLI** checkbox.
1. Click the copy button next to the field. Fiddler Everywhere confirms with the **CLI Path Copied!** message.

The copied value is the folder that contains `fiddler-cli` on Windows and macOS, and the full path to the executable on Linux. The location depends on your operating system and installation:

| Operating System | Field | Copied Value |
|:-----------------|:------|:-------------|
| Windows | **CLI Directory** | `<installation folder>\resources\app.asar.unpacked\out\cli`<br>For a per-user installation, for example, `%LOCALAPPDATA%\Programs\Fiddler Everywhere\resources\app.asar.unpacked\out\cli`. Add this folder to `PATH`. |
| macOS | **CLI Directory** | `/Applications/Fiddler Everywhere.app/Contents/Resources/app.asar.unpacked/out/cli`. Add this folder to `PATH`. |
| Linux (AppImage) | **CLI Executable** | The full path to `fiddler-cli`, inside the mounted AppImage. The path is temporary and valid only while Fiddler Everywhere is running. Adding it to `PATH` is not recommended. See [Linux](#linux). |

>important Always use the path shown in the **CLI Directory** field of your installation. The folder differs between per-user and per-machine installations on Windows and if you install the app in a custom location.

### Windows

Open **PowerShell** or **Command Prompt** and use one of the following options.

The examples use the `LOCALAPPDATA` environment variable (`%LOCALAPPDATA%` in Command Prompt and `$env:LOCALAPPDATA` in PowerShell), which points to `C:\Users\<user>\AppData\Local` and matches the default per-user installation folder. Don't use `%APPDATA%`&mdash;it points to the `Roaming` folder, which is a different location. If you installed Fiddler Everywhere per machine or in a custom folder, replace the variable-based part of the path with the folder from the **CLI Directory** field.

**Option 1: Run the executable by its full path**

Paste the copied folder, append `\fiddler-cli.exe`, and add the command. In PowerShell, put the path in quotes and prefix it with the call operator (`&`) because it contains spaces:

```powershell
# Windows PowerShell
& "$env:LOCALAPPDATA\Programs\Fiddler Everywhere\resources\app.asar.unpacked\out\cli\fiddler-cli.exe" help
```

```bat
:: Command Prompt
"%LOCALAPPDATA%\Programs\Fiddler Everywhere\resources\app.asar.unpacked\out\cli\fiddler-cli.exe" help
```

**Option 2: Add the folder to PATH for the current terminal session only**

The change is lost when you close the terminal:

```powershell
# Windows PowerShell
$env:Path += ";$env:LOCALAPPDATA\Programs\Fiddler Everywhere\resources\app.asar.unpacked\out\cli"
fiddler-cli help
```

```bat
:: Command Prompt
set "PATH=%PATH%;%LOCALAPPDATA%\Programs\Fiddler Everywhere\resources\app.asar.unpacked\out\cli"
fiddler-cli help
```

**Option 3: Add the folder to the user PATH permanently**

Use the Windows settings:

1. Press the **Windows** key, type `environment variables`, and select **Edit environment variables for your account**.
1. In the **User variables** list, select **Path** and click **Edit**.
1. Click **New** and paste the folder that contains `fiddler-cli.exe`. Don't include `fiddler-cli.exe` in the value.
1. Click **OK** in all dialogs.
1. Open a **new** terminal window. Terminals that were already open don't see the change.

Alternatively, run the following command in PowerShell. Replace the folder with the one for your installation:

```powershell
# Windows PowerShell
$cliFolder = "$env:LOCALAPPDATA\Programs\Fiddler Everywhere\resources\app.asar.unpacked\out\cli"
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if (($userPath -split ";") -notcontains $cliFolder) {
    [Environment]::SetEnvironmentVariable("Path", "$userPath;$cliFolder", "User")
}
```

Open a new terminal window and verify the setup:

```powershell
where.exe fiddler-cli
fiddler-cli help
```

>tip Avoid the `setx PATH ...` command. It truncates values longer than 1024 characters and can damage your existing `PATH`.

### macOS

Open **Terminal** and use one of the following options.

**Option 1: Run the executable by its full path**

Paste the copied folder, append `/fiddler-cli`, and add the command. Wrap the path in quotes because it contains a space:

```sh
"/Applications/Fiddler Everywhere.app/Contents/Resources/app.asar.unpacked/out/cli/fiddler-cli" help
```

**Option 2: Create a symbolic link in /usr/local/bin**

The `/usr/local/bin` folder is usually already part of your `PATH`, so a symbolic link makes the command available in every terminal:

```sh
sudo mkdir -p /usr/local/bin
sudo ln -sf "/Applications/Fiddler Everywhere.app/Contents/Resources/app.asar.unpacked/out/cli/fiddler-cli" /usr/local/bin/fiddler-cli
```

Enter your administrator password when prompted. Open a new terminal window and verify the setup:

```sh
which fiddler-cli
fiddler-cli help
```

**Option 3: Add the folder to PATH in your shell profile**

Add the folder that contains `fiddler-cli` to your shell profile. Current macOS versions use `zsh` by default, so the profile is `~/.zshrc`. If you use `bash`, use `~/.bash_profile` instead.

```sh
echo 'export PATH="$PATH:/Applications/Fiddler Everywhere.app/Contents/Resources/app.asar.unpacked/out/cli"' >> ~/.zshrc
source ~/.zshrc
```

Verify the setup:

```sh
which fiddler-cli
fiddler-cli help
```

If you moved the application out of the `/Applications` folder, replace the folder in the commands with the one from the **CLI Directory** field.

### Linux

Fiddler Everywhere for Linux is distributed as an AppImage. An AppImage is mounted to a temporary folder while the application is running, so the **CLI Executable** path is **temporary**&mdash;it is valid only while Fiddler Everywhere is running and typically changes with each start.

<!-- TODO verify: Confirm that the AppImage mount path changes on each start and that the CLI executable cannot be used after Fiddler Everywhere closes. -->

Because of that, use the full path of the running instance instead of adding a folder to the `PATH` permanently:

1. Start Fiddler Everywhere.
1. Open **Settings** > **Connections** and click the copy button next to the **CLI Executable** field.
1. In a terminal, run the command with the copied path:

    ```sh
    "<copied path>" help
    ```

    For example, with the path pasted between quotes:

    ```sh
    "/tmp/.mount_Fiddle1a2b3c/resources/app.asar.unpacked/out/cli/fiddler-cli" status
    ```

To use the shorter `fiddler-cli` command during the current Fiddler Everywhere session, create a temporary symbolic link or an alias to the copied path:

```sh
# Symbolic link in ~/.local/bin (make sure the folder is part of your PATH)
mkdir -p ~/.local/bin
ln -sf "<copied path>" ~/.local/bin/fiddler-cli

# Or, an alias for the current terminal session only
alias fiddler-cli='"<copied path>"'
```

Repeat these steps after you restart Fiddler Everywhere, because the copied path changes. If `~/.local/bin` is not part of your `PATH`, add it to your shell profile:

```sh
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

>important In an AppImage installation, the copied executable path is available only while that AppImage is mounted. A link or alias to that path will not provide a reliable way to launch the application after it exits. Start Fiddler Everywhere and copy its current CLI path again.

<!-- TODO verify: Confirm whether the CLI can be copied to a permanent location on Linux and still start the AppImage through ~/.fiddler/cli-config.json. -->

## Running Commands

Run `fiddler-cli launch` before using application commands. If Fiddler Everywhere is already running, `launch` reuses that instance and waits until it is ready. Other commands do not start the application; they report `not_running` if it is not running. Help is available without a running instance.

### Launching and Exiting Fiddler Everywhere

```sh
fiddler-cli launch
fiddler-cli start
fiddler-cli stop
fiddler-cli exit
```

By default, `launch` starts Fiddler Everywhere without showing its window and waits until the application is ready. The desktop application still runs in the background&mdash;it is not a fully headless application. Starting Fiddler Everywhere from the desktop continues to show the window as usual.

Use `fiddler-cli launch --visible` to show the window, or `fiddler-cli show` to show it later. If the application is already running, `launch` reports that `--visible` and `--clean` were not applied. Exit the running instance and launch again to apply either option.

When sign-in is required, `launch` prints a sign-in link and opens it in a browser when available. Complete sign-in in the browser. If a link is unavailable, use `fiddler-cli show` to sign in through the window. If the license agreement requires acceptance, the CLI shows the window and waits for you to accept it; it does not accept the agreement on your behalf. The readiness wait is capped at 10 minutes. For license or update errors, use `fiddler-cli show` to resolve the issue in the application.

The `exit` command shuts down Fiddler Everywhere without a confirmation prompt. If AutoSave is enabled, live sessions are saved before exit. Unsaved work and live sessions that AutoSave has not saved are lost.

### Starting with Temporary Data

Use `fiddler-cli launch --clean` to start with temporary local data. Fiddler Everywhere seeds the temporary data from your current settings but skips shared cloud data. Saved snapshots, loaded rules, scripts, tabs, and AutoSave archives in this mode are temporary. Script approvals last only for this launch. The temporary folder is removed on normal exit, so export anything you need to keep before exiting.

`--clean` can be combined with `--visible`:

```sh
fiddler-cli launch --clean --visible
```

### Getting Help

To list the available commands, run any of the following:

```sh
fiddler-cli help
fiddler-cli --help
fiddler-cli -h
fiddler-cli
```

<!-- TODO screenshot: Terminal output of "fiddler-cli help" -->

### Quoting Arguments

Arguments are positional. Quote values that contain spaces or characters that your shell interprets, such as `&`, `?`, or `|`:

```powershell
# Windows PowerShell
fiddler-cli bpu "example.com/api?debug=true"
```

```sh
# macOS and Linux
fiddler-cli bpu 'example.com/api?debug=true'
```

## Examples

The following examples show common tasks. Start Fiddler Everywhere with `fiddler-cli launch` first. For all commands, see the [Fiddler CLI Command Reference](slug://fiddler-cli-commands).

**Check the state of Fiddler Everywhere**

```sh
fiddler-cli status
```

```txt
userSignedIn: True
proxyEnabled: False
scriptingEnabled: False
```

**Start capturing, do your work, and stop capturing**

```sh
fiddler-cli start
fiddler-cli stop
```

**Pause requests to a specific URL, inspect them in Fiddler Everywhere, and resume**

```sh
fiddler-cli bpu example.com/api
fiddler-cli go
fiddler-cli bpu
```

The last command clears the breakpoint.

**Redirect a host to a local server temporarily**

```sh
fiddler-cli overridehost example.com localhost:5000
fiddler-cli overridehost
```

The last command clears the host override.

**Export the captured sessions to a SAZ file**

```powershell
# Windows PowerShell
fiddler-cli dump C:\captures
```

```sh
# macOS and Linux
fiddler-cli dump ~/captures
```

**Use the exit code in a script**

```sh
fiddler-cli start && echo "Capturing started"
```

>tip If you didn't add the CLI folder to your `PATH`, replace `fiddler-cli` in the examples with the full path to the executable. See [Setting Up the CLI Path](#setting-up-the-cli-path).

## Restrictions

The following restrictions apply to Fiddler CLI commands:

- **Enabled setting**&mdash;The **Enable Fiddler CLI** option must be turned on. It is off by default.
- **Sign-in and license**&mdash;Most application commands require a signed-in Fiddler account with a valid license. Otherwise, the CLI reports the `sign_in_required` or `license_required` error. `help`, `status`, `show`, `hide`, and `exit` don't require sign-in; `launch` waits for sign-in and readiness.
- **Subscription tier**&mdash;The Fiddler CLI is available for the **Pro** and **Enterprise** subscription tiers. If your account's plan doesn't include the CLI, commands fail with the `policy_blocked` error.
- **Enterprise policy**&mdash;Administrators can disable the CLI through the `DisableCLI` [managed app configuration](slug://fe-restrict-policies) key. When the policy is active, commands fail with the `policy_blocked` error.
- **Custom commands**&mdash;Commands implemented in a script run only when scripting is enabled and the script that handles them is active. For details, see [Custom CLI Commands](slug://fiddler-script-cli-commands).

## Output and Exit Codes

The CLI prints successful results to the standard output and errors to the standard error. Control characters in the output are escaped (for example, as `\u{1b}`), so command output cannot change the state of your terminal.

An error message can include the following additional lines:

- `Suggested action:`&mdash;Describes how to resolve the problem.
- `You can follow the quick link:`&mdash;A link that opens the relevant page, such as the sign-in page or the **Scripting** settings.
- `errorCode:`&mdash;A machine-readable [error code](#troubleshooting).

For example:

```txt
Sign-in is required before this Fiddler CLI command can run.
Suggested action: Open Fiddler Everywhere, sign in, and run the command again.
You can follow the quick link: https://...
errorCode: sign_in_required
```

The CLI returns one of the following exit codes:

| Exit Code | Meaning |
|:----------|:--------|
| `0` | The command succeeded, or the CLI printed the help. |
| `1` | The command ran but failed, or the CLI could not connect to or start Fiddler Everywhere. Also returned when the CLI is disabled or the command is cancelled with **Ctrl+C**. |
| `2` | Usage error: the command syntax or the number of arguments is invalid, or no built-in command or active script handled the command. |

Use the exit code to check the result in scripts. For example:

```powershell
# Windows PowerShell
fiddler-cli start
if ($LASTEXITCODE -ne 0) { Write-Error "Could not start capturing." }
```

```sh
# macOS and Linux
if ! fiddler-cli start; then
  echo "Could not start capturing." >&2
fi
```

## Troubleshooting

### The Command Is Not Found

If your terminal reports that it doesn't recognize the command, the folder of the CLI executable is not on your `PATH`:

- Windows PowerShell: `fiddler-cli : The term 'fiddler-cli' is not recognized as the name of a cmdlet, function, script file, or operable program.`
- Command Prompt: `'fiddler-cli' is not recognized as an internal or external command, operable program or batch file.`
- macOS and Linux: `fiddler-cli: command not found`

To resolve the problem, set up the CLI path as described in [Setting Up the CLI Path](#setting-up-the-cli-path), and open a new terminal window after changing the `PATH`.

### The CLI Is Disabled

The `Fiddler CLI is currently disabled.` message means that the **Enable Fiddler CLI** option is off. Enable it in **Settings** > **Connections** and click **Save**.

### Error Codes

When a command fails, the CLI prints an error message and an `errorCode` value. The following table describes the error codes and how to resolve them.

| Error Code | Message | Resolution |
|:-----------|:--------|:-----------|
| `unknown_command` | `This command is not recognized as a built-in or custom command.` or `No built-in command or active script handled this command.` | Check the command spelling and run `fiddler-cli help`. For custom commands, make sure that the active script's `OnCliCommand` handler handles the command. |
| `invalid_arguments` | Varies by command&mdash;for example, `Usage: urlreplace <find> <replace> or urlreplace.` or `Response status must be an integer from 100 through 599.` | Correct the command arguments. See the [Fiddler CLI Command Reference](slug://fiddler-cli-commands). |
| `not_running` | `Fiddler Everywhere is not running.` | Run `fiddler-cli launch` before the application command. |
| `not_ready` | Varies&mdash;for example, Fiddler Everywhere is still restoring the sign-in state, still initializing backend services, or the main window is not available. | Wait until Fiddler Everywhere finishes starting and run the command again. |
| `launch_timeout` | `Fiddler Everywhere started, but it was not ready after 10 minutes.` | Run `fiddler-cli show` and complete the remaining steps in the window. |
| `exit_timeout` | `Timed out waiting for Fiddler Everywhere to exit.` | Check the application before retrying. |
| `sign_in_required` | `Sign-in is required before this Fiddler CLI command can run.` | Sign in to Fiddler Everywhere (use the link in the output) and run the command again. |
| `license_required` | `A valid Fiddler Everywhere license is required before this Fiddler CLI command can run.` | Open Fiddler Everywhere and check your license or account state. |
| `eula_required` | `The Fiddler Everywhere license agreement must be accepted before this Fiddler CLI command can run.` | Run `fiddler-cli show` and accept the agreement in the window. |
| `update_required` | `This version of Fiddler Everywhere is no longer supported for your license, so Fiddler CLI commands cannot run.` | Run `fiddler-cli show` and update Fiddler Everywhere. |
| `script_unavailable` | Varies&mdash;scripting is disabled, no valid script is active, scripting was disabled after repeated script failures, or the active script has no `OnCliCommand` handler. | Open the **Scripting** tab, enable scripting, and activate a valid script that has an `OnCliCommand` handler. See [Custom CLI Commands](slug://fiddler-script-cli-commands). |
| `script_execution_failed` | `The active script could not execute this command: ...` | Review the runtime diagnostics in the **Scripting** tab and fix the `OnCliCommand` handler. |
| `policy_blocked` | `Fiddler CLI is disabled by the DisableCLI enterprise policy.` or `Fiddler CLI is disabled by the CLI quota for this account.` | Contact your Fiddler administrator, or check whether your subscription tier includes the Fiddler CLI. |
| `proxy_unavailable` | `Failed to enable the proxy: ...` or `Failed to disable the proxy: ...` | Check the proxy state in Fiddler Everywhere and make sure that the proxy settings are not restricted on your machine. |
| `operation_in_progress` | `Another Fiddler CLI session command is in progress. Try again when it completes.` | Wait until the running `clear`, `cls`, or `dump` command completes and try again. |
| `operation_failed` | Varies&mdash;for example, `The command failed unexpectedly.`, `Timed out waiting for Fiddler Everywhere to start.`, or details about a failed session export. | Read the message details and run the command again. |
| `protocol_mismatch` | `Fiddler CLI protocol version mismatch ...` | The `fiddler-cli` command and the running Fiddler Everywhere instance come from different versions. Restart Fiddler Everywhere so that both versions match. |

<!-- TODO verify: Confirm the exact wording of the protocol-mismatch message in a build that includes the Fiddler CLI rename (PR 5877). -->

The following message is related to the CLI configuration:

- `Could not find Fiddler Everywhere at '...'. Start or reinstall Fiddler Everywhere.`&mdash;The CLI cannot locate the application. Start Fiddler Everywhere manually, or reinstall it if the application files are missing.
- `Could not find appPath in ~/.fiddler/cli-config.json. Start Fiddler Everywhere to refresh it.`&mdash;(Linux only) The CLI configuration is missing or incomplete. Start Fiddler Everywhere manually once.

## See Also

- [Fiddler CLI Command Reference](slug://fiddler-cli-commands)
- [Custom CLI Commands](slug://fiddler-script-cli-commands)
- [Connections Settings](slug://connections-submenu)
- [Scripting Overview](slug://fiddler-script)
- [Managed App Configuration](slug://fe-restrict-policies)
