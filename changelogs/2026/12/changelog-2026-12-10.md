# [Claude docs changes for December 10th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/6621a48417e934ddaa17a4754c222271fefe4d6a) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/6621a48417e934ddaa17a4754c222271fefe4d6a)]

## Executive Summary
- Claude Code 2.1.341: sandboxed Bash commands no longer read saved SSH, cloud and similar logins (`~/.ssh`, `~/.aws`, `~/.config/gcloud`, and others) by default. Use `sandbox.filesystem.allowRead` or `sandbox.credentials.preset: "none"` to opt back in.
- The VS Code extension docs are split into a setup page, a usage guide, a settings and shortcuts reference, and a troubleshooting page. They also add plugin management, side questions and a prompt cache clock.
- The API adds async tools for the Messages API and for Managed Agents. Claude can keep working while slow tool calls run.
- New API reference sections cover Managed Agents on Amazon Bedrock, connectors and connector requests, and an IP allowlist Admin API.
- Self-hosted Managed Agents gain risk detection, pausing agents, workload authorization grants and email docs.

## New Claude Code versions

### [2.1.341](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/versions/2.1.341.md)

#### New features

* Added the `customHeadersHelper` setting, a command that adds HTTP headers to model requests for gateways that need short-lived tokens
* Added "Compare against" to a session's Changes pane at claude.ai/code, to compare pushed commits with another GitHub branch
* Cloud sessions now resume subagents automatically after a restart
* Self-hosted runner: added `--health-host`, a `/readyz` page and new metrics
* Claude Tag: added a read-only level for github.com repositories

#### Existing feature improvements

* Faster compaction: `/compact`, auto-compact and `/rewind` write the summary directly
* Faster plugin loading when you have many plugins, especially on Windows
* Agents view: finished agents stay ready for up to 4 hours instead of 1
* Plan approval: typing while "Yes" is selected now sends your words to Claude as feedback
* Linux and WSL now explain why the sandbox can't start
* Turning auto mode off for an organization now also applies to running sessions
* [VSCode] Faster long chats and session history. Permission prompts keep the keyboard in the message box. Pasted text up to about 150 KB is accepted.
* Behavior changes:
  * Sandboxed commands no longer read saved SSH and cloud logins by default.
  * `claude -p` stops before continuing another account's session. `--allow-account-switch` overrides this.
  * Demo mode and background sessions ask for folder trust.
  * Claude asks before using a worktree of an untrusted repository, such as a submodule.
  * Dialog key hints are now lower case.
  * Windows Bash asks before writing, moving or deleting `.lnk` and system files, and refuses most commands whose backslashes a `PreToolUse` hook doubled.
  * MCP sign-in port selection changed. Use `--callback-port` if your provider accepts only one port.

#### Major bug fixes

* Fixed sessions starting in auto mode when `"defaultMode": "default"` is set in managed or user settings
* Fixed remote MCP servers asking users to sign in again, and images being dropped from conversations
* Fixed compaction failing with many large images, and "Autocompact is thrashing"
* Fixed scheduled and background sessions running twice, repeating prompts after a restart, or losing sign-in on macOS
* Fixed memory growing by a gigabyte or more when editing large files many times in one turn
* Fixed `claude doctor`, `claude update` and plugin installs hanging for up to 10 minutes
* Fixed managed settings (MDM and `managed-settings.json`) being ignored in some cases, including macOS profiles with a `Settings` key
* Fixed Vertex requests refused since 2.1.340 (new `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS` variable)
* Fixed Remote Control connection and session title problems

-----

## Claude Code changes

### New Documents

#### [vs-code-guide](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/vs-code-guide.md) [[Source](https://code.claude.com/docs/en/vs-code-guide)]

A new guide split out of the VS Code page. It labels the parts of the extension window and covers using the chat panel, adding files, switching models and permission modes, reviewing and undoing edits, resuming sessions, and connecting MCP servers, plugins and Chrome.

#### [vs-code-settings](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/vs-code-settings.md) [[Source](https://code.claude.com/docs/en/vs-code-settings)]

A new reference for VS Code extension settings, commands and keyboard shortcuts. It covers the **New Look** setting and using the CLI with VS Code, and has an uninstall section.

#### [vs-code-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/vs-code-troubleshooting.md) [[Source](https://code.claude.com/docs/en/vs-code-troubleshooting)]

A new troubleshooting page for the VS Code extension. It maps error messages to fixes for install, startup and sign-in problems and for missing buttons, shortcuts or conversations.

### Changed documents

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* The example hook scripts (bash and PowerShell) now deny the tool call if they can't read their input. [[line 97](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/hooks.md?plain=1#L97)] [[Source](https://code.claude.com/docs/en/hooks#how-a-hook-resolves)]
* HTTP hooks need the URL's host in `sandbox.network.allowedDomains` when the Bash sandbox is on. [[line 519](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/hooks.md?plain=1#L519)] [[Source](https://code.claude.com/docs/en/hooks#http-hook-fields)]

#### [interactive-mode](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/interactive-mode.md) [[Source](https://code.claude.com/docs/en/interactive-mode)]

* New "Side questions in VS Code" section. `/btw` opens a panel with a persistent thread. [[line 714](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/interactive-mode.md?plain=1#L714)] [[Source](https://code.claude.com/docs/en/interactive-mode#side-questions-in-vs-code)]
* `Shift+Left` and `Shift+Right` step through earlier `/btw` answers. [[line 699](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/interactive-mode.md?plain=1#L699)] [[Source](https://code.claude.com/docs/en/interactive-mode#side-questions-with-btw)]
* Queued messages show in gray, and some messages can't move to the background. [[line 368](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/interactive-mode.md?plain=1#L368)] [[Source](https://code.claude.com/docs/en/interactive-mode#queue-messages-while-claude-works)]
* A clickable GitLab `MR !N` badge appears in the footer. [[line 838](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/interactive-mode.md?plain=1#L838)] [[Source](https://code.claude.com/docs/en/interactive-mode#gitlab-merge-requests)]
* The task list's expanded state is restored on resume. [[line 727](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/interactive-mode.md?plain=1#L727)] [[Source](https://code.claude.com/docs/en/interactive-mode#task-list)]

#### [managed-mcp](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/managed-mcp.md) [[Source](https://code.claude.com/docs/en/managed-mcp)]

* Block `managed-mcp.json` servers with `deniedMcpServers`. These servers skip the `allowedMcpServers` check unless they use `${VAR}` expansion. [[line 110](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/managed-mcp.md?plain=1#L110)] [[Source](https://code.claude.com/docs/en/managed-mcp#how-allowlists-and-denylists-apply-to-the-managed-set)]
* Added upgrade guidance for v2.1.304 and earlier, and a version table. [[line 112](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/managed-mcp.md?plain=1#L112)] [[Source](https://code.claude.com/docs/en/managed-mcp#how-allowlists-and-denylists-apply-to-the-managed-set)]
* To make the allowlist authoritative, set `allowManagedMcpServersOnly: true` together with `allowedMcpServers`. [[line 247](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/managed-mcp.md?plain=1#L247)] [[Source](https://code.claude.com/docs/en/managed-mcp#policy-based-control-with-allowlists-and-denylists)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* New section on saving an auto-compact window for cloud sessions with `/autocompact`. [[lines 931-941](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/model-config.md?plain=1#L931-L941)] [[Source](https://code.claude.com/docs/en/model-config#save-an-auto-compact-window-for-cloud-sessions)]
* `/autocompact 1M` gives the full 1M window in cloud sessions, and closing the prompt changes no setting. [[line 987](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/model-config.md?plain=1#L987)] [[Source](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)]
* The `sonnet` and `opus` alias descriptions were reworded. [[line 31](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/model-config.md?plain=1#L31)] [[Source](https://code.claude.com/docs/en/model-config#model-aliases)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* The VS Code setting `claudeCode.initialPermissionMode` sets the default mode. [[line 209](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/permission-modes.md?plain=1#L209)] [[Source](https://code.claude.com/docs/en/permission-modes#switch-permission-modes)]
* Plan mode can be made the project default with `defaultMode: plan`. [[line 322](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/permission-modes.md?plain=1#L322)] [[Source](https://code.claude.com/docs/en/permission-modes#set-plan-mode-as-the-default)]
* Folders of plugins that load in place from a local marketplace are now protected directories. [[line 797](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/permission-modes.md?plain=1#L797)] [[Source](https://code.claude.com/docs/en/permission-modes#protected-paths)]

#### [plugins/install](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/plugins/install.md) [[Source](https://code.claude.com/docs/en/plugins/install)]

* New "Manage plugins in VS Code" section. It covers configuring, disabling and uninstalling plugins and managing marketplaces with `/plugins`. [[line 396](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/plugins/install.md?plain=1#L396)] [[Source](https://code.claude.com/docs/en/plugins/install#manage-marketplaces)]
* Plugin details show context cost estimates ("Every turn" and "When invoked"). [[line 52](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/plugins/install.md?plain=1#L52)] [[Source](https://code.claude.com/docs/en/plugins/install#install-a-plugin)]
* Typing `/plugin install` with a git address installs at user scope without a confirmation step on v2.1.339 and later. [[line 225](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/plugins/install.md?plain=1#L225)] [[Source](https://code.claude.com/docs/en/plugins/install#add-and-install-in-a-session)]
* Plugins with a `command` source ask you to accept the command. Removing a marketplace can uninstall its plugins. [[line 184](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/plugins/install.md?plain=1#L184)] [[Source](https://code.claude.com/docs/en/plugins/install#install-from-your-shell)]
* Plugins synced from claude.ai are listed as `<name>@synced`. [[line 165](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/plugins/install.md?plain=1#L165)] [[Source](https://code.claude.com/docs/en/plugins/install#plugins-from-your-claudeai-account)]

#### [prompt-caching](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/prompt-caching.md) [[Source](https://code.claude.com/docs/en/prompt-caching)]

* New "Check the prompt cache in VS Code" section describing the cache countdown clock in the prompt box. [[lines 334-346](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/prompt-caching.md?plain=1#L334-L346)] [[Source](https://code.claude.com/docs/en/prompt-caching#check-the-prompt-cache-in-vs-code)]
* `/reload-plugins` now also works in non-interactive sessions. [[line 155](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/prompt-caching.md?plain=1#L155)] [[Source](https://code.claude.com/docs/en/prompt-caching#when-plugin-changes-apply)]

#### [routines](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/routines.md) [[Source](https://code.claude.com/docs/en/routines)]

* Team and Enterprise Owners can turn scheduled tasks off for all members. [[line 32](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/routines.md?plain=1#L32)] [[Source](https://code.claude.com/docs/en/routines#automate-work-with-scheduled-tasks)]
* Tasks can be created from the web, Desktop or CLI, all writing to the same cloud account. [[line 49](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/routines.md?plain=1#L49)] [[Source](https://code.claude.com/docs/en/routines#create-a-scheduled-task)]
* Troubleshooting now covers organization policies that disable cloud sessions. [[line 503](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/routines.md?plain=1#L503)] [[Source](https://code.claude.com/docs/en/routines#schedule-returns-unknown-command)]

#### [sandboxing](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/sandboxing.md) [[Source](https://code.claude.com/docs/en/sandboxing)]

* New "Credentials hidden by default" section. It lists SSH, AWS, gcloud, Azure, Okta, Vault, Terraform, GnuPG and Claude Code token locations, with opt-outs and caveats. [[lines 401-459](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/sandboxing.md?plain=1#L401-L459)] [[Source](https://code.claude.com/docs/en/sandboxing#protect-credentials)]
* New "Hidden credentials in Claude Desktop" section, with guidance for admins. [[line 436](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/sandboxing.md?plain=1#L436)] [[Source](https://code.claude.com/docs/en/sandboxing#credentials-hidden-by-default)]
* The sandbox covers shell commands only. File tools, MCP servers and command hooks run outside it. [[line 7](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/sandboxing.md?plain=1#L7)] [[Source](https://code.claude.com/docs/en/sandboxing#configure-the-sandboxed-bash-tool)]
* A deny entry holds inside a wider `allowRead` (examples with `~/.env`). [[line 292](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/sandboxing.md?plain=1#L292)] [[Source](https://code.claude.com/docs/en/sandboxing#configure-sandboxing)]
* New troubleshooting entries: writes failing when the home directory is behind a symlink, "you aren't logged in" from `aws`, `gcloud`, `az` or `vault`, GPG "No secret key", and SSH key problems for Git. [[line 980](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/sandboxing.md?plain=1#L980)] [[Source](https://code.claude.com/docs/en/sandboxing#writes-to-an-allowed-path-fail-when-your-home-directory-is-behind-a-symlink)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* New `customHeadersHelper` setting for rotating gateway headers. [[line 68](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/settings-reference.md?plain=1#L68)] [[Source](https://code.claude.com/docs/en/settings-reference#settings-index)]
* New `sandbox.credentials.preset` setting. [[line 190](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/settings-reference.md?plain=1#L190)] [[Source](https://code.claude.com/docs/en/settings-reference#settings-index)]

#### [sub-agents](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/sub-agents.md) [[Source](https://code.claude.com/docs/en/sub-agents)]

* Updated (about 35 lines changed). Details were not reviewed.

#### [vs-code](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/claude-code/vs-code.md) [[Source](https://code.claude.com/docs/en/vs-code)]

* Cut down to install and first-conversation content. The usage, settings and troubleshooting material moved to the three new `vs-code-*` pages.

#### Other Claude Code pages

* `managed-settings`, `server-managed-settings`, `permissions`, `plugins/host-marketplace`, `plugins/cli-reference`, `plugins/components`, `plugins/loading`, `plugins/troubleshooting`, `sessions`, `skills` and `worktrees` also received updates. They mostly add VS Code cross-references, plugin command sources, and the new sandbox and credentials behavior.

-----

## API changes

### New Documents

#### [Async tools (Messages API)](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/agents-and-tools/tool-use/async-tools.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools)]

Seven new pages, with `async-tools` as the entry point (`async-tool-loop`, `async-tool-errors`, `async-tools-with-other-features`, `make-tool-calls-async`, `manage-async-tool-calls` and `handle-async-tool-output-safely` cover the details). They show how to answer a slow tool call right away, let Claude keep working, and send the tool's result when it's ready.

#### [Async tools (Managed Agents)](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/managed-agents/async-tools.md) [[Source](https://platform.claude.com/docs/en/managed-agents/async-tools)]

Eight new pages under `managed-agents/async-tools*` (tutorial, run, manage, rules, errors, features, safety). They cover letting agents keep working and respond to messages while tool calls run.

#### [ip-allowlist-api](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/manage-claude/ip-allowlist-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/ip-allowlist-api)]

A beta Admin API (`admin-ip-allowlist-2026-10-22`) to read and replace an organization's IP allowlist. It can't turn the allowlist on or off. The page also covers credentials for Console and claude.ai organizations.

#### [compliance-security-posture/roles](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/manage-claude/compliance-security-posture/roles.md) [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/roles)]

Explains which roles can see, attest on, or turn off the Security posture page, and who can read, change and delete comments. A companion page, [refused-saves](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/manage-claude/compliance-security-posture/refused-saves.md), explains why a save is refused and what to do first.

#### [managed-agents/self-hosted risk detection](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/managed-agents/self-hosted/risk-detection.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/risk-detection)]

Daily Claude review of agent sessions on self-hosted Managed Agents, with alerts and automatic pausing of risky agents. Subpages cover setup, settings and limits, pricing, investigating a flagged agent, and troubleshooting.

#### Other new self-hosted Managed Agents pages

* [pause-an-agent](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/managed-agents/self-hosted/pause-an-agent.md)
* [keep-a-pause-through-a-database-restore](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/managed-agents/self-hosted/keep-a-pause-through-a-database-restore.md)
* [stop-a-sandbox](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/managed-agents/self-hosted/stop-a-sandbox.md)
* [workload-authorization-grants](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/managed-agents/self-hosted/workload-authorization-grants.md)
* [accept-workload-authorization-grants](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/managed-agents/self-hosted/accept-workload-authorization-grants.md) (and a Keycloak variant)
* [email](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/managed-agents/self-hosted/email.md)

#### [api/beta/bedrock](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/api/beta/bedrock.md) [[Source](https://platform.claude.com/docs/en/api/beta/bedrock)]

A new API reference tree (about 40 pages) for Managed Agents on Amazon Bedrock. It covers agents, agent versions, memory stores (memories and memory versions) and sessions (events, threads).

#### [api/beta/organization connectors](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/api/beta/organization/connectors.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/connectors)]

New organization Admin API reference pages:
* Connectors (list, retrieve, RBAC roles)
* Connector requests (approve, deny, list, retrieve, requesters)
* Connector request blocks (set, list, retrieve, delete)
* Claude Tag bundle plugins and repositories
* IP allowlist (retrieve, update)

#### [user-profiles/check-eligibility](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/manage-claude/user-profiles/check-eligibility.md) [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/check-eligibility)]

New API page for checking user profile eligibility.

### Changed documents

#### [api/beta](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/api/beta.md) [[Source](https://platform.claude.com/docs/en/api/beta)]

* The beta API reference was regenerated with large changes. It now includes the Bedrock, organization connectors and IP allowlist endpoints. The same changes appear in the per-language SDK references (Python, TypeScript, Go, Java, Ruby, C#, PHP and CLI).

#### [api/beta/sessions](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/api/beta/sessions.md) [[Source](https://platform.claude.com/docs/en/api/beta/sessions)]

* Session and session event schemas were substantially expanded, with matching changes in `sessions/events` and in every SDK reference.

#### [api/compliance](https://github.com/gpambrozio/ClaudeDocs/blob/6621a48417e934ddaa17a4754c222271fefe4d6a/docs-md/api/api/compliance.md) [[Source](https://platform.claude.com/docs/en/api/compliance)]

* The Compliance API reference was expanded, with extensive additions to `compliance/activities`.
