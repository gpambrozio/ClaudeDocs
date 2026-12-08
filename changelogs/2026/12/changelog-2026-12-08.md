# [Claude docs changes for December 8th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/ae90677b40c38134c3566016643deb8ee22033a3) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/ae90677b40c38134c3566016643deb8ee22033a3)]

## Executive Summary
- Claude Code 2.1.339 changes auto mode: its built-in safety check is ending for sessions that don't get the server-side check, and auto mode now asks you in more cases instead of refusing. New docs explain how to stop approval prompts behind a gateway and the new `fallback_check` marker on classifier requests.
- `/ship` watches now work on native Windows (Git for Windows and v2.1.339 or later). There is also a new guide for saving a git sign-in so a watch can push without prompting.
- The VS Code extension's new look is now the default for new installs. It adds suggested tasks, Find in chat, session renaming and MCP input forms, and the Web tab is now called Cloud.
- Self-hosted Managed Agents docs add a procedure for applying settings changes and detailed rules for rotating agent-identity signing keys, including after a leak.
- The Workspaces API gains a `user_profile_ids` list filter, and a user profile can't be deleted until every Workspace that uses it is archived.

## New Claude Code versions

### [2.1.339](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/versions/2.1.339.md)

#### New features

* Added Haiku 5.5 to `/model` on Bedrock, Vertex and Foundry
* Added a prompt before a conversation continues on a different account or organization than it started on, plus `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` to turn the account dialog off
* Added Remote Control, `/background` and `/fork` to Code Mode, and live output for running commands in Remote Control sessions
* Added warnings that auto mode's built-in safety check is ending, including what changes for hooks that edit tool input
* Mods: `$.model.complete` and `$.model.stream` accept messages, tools and a `from` option that continues a conversation from its cached prefix
* VS Code: the new look is the default for new installs (turn off `claudeCode.newLook` to go back). It adds suggested tasks, Find in chat (Ctrl/Cmd+F), session renaming by Claude, MCP input forms, and next/previous session and prompt commands
* Claude Code on the web: added Copy session ID to the session menu
* Remote Control: added a folder picker for new sessions at claude.ai/code

#### Existing feature improvements

* Subagent launches are less likely to pick a costlier model than the session's
* Lower memory use, especially in folders with very many files
* Multiple-choice questions: type on any option to answer in your own words. Option previews and the "Chat about this" row were removed
* Switching to auto mode mid-reply on a direct connection asks for approval less often
* Auto mode now asks instead of refusing in more cases when its safety check can't run, including new hosts that sandboxed commands try to reach
* Better retry behavior on Vertex and Foundry when a server error cuts off a response
* Binaries are now compiled ahead of time for every platform. They ignore `BUN_INSPECT` and most `BUN_OPTIONS`, and Linux and macOS need a stack limit of at least 540 KB
* Permission prompts and questions now wait while you have an unsent message
* Remote Control asks in the terminal before turning on by default. Remove `disableRemoteControl: true` to get it back where it is now off
* Edits to a plugin loaded from a local marketplace folder ask first in default and accept edits modes
* `/plugin install <name>@<marketplace>` installs at user scope immediately, and open sessions load newly installed plugins on their own
* HTTP hooks behind a company proxy with the Bash sandbox on need each hook's host in `sandbox.network.allowedDomains`
* macOS: computer use requires macOS 14 or later
* Self-hosted runner (breaking): `--trust-workspace false` and read-only Kubernetes ConfigMap or Secret config are now handled differently. Review your settings before updating
* Removed auto mode's one-time question before its first read outside the working directories

#### Major bug fixes

* Fixed worktrees being removed while work had just been saved in them or a workflow was running
* Fixed Edit rewriting every line ending in files that mix CRLF and LF
* Fixed the first message after a pause or resume being sent and counted twice
* Fixed recurring scheduled tasks skipping runs and firing extra times on `*/11` and `*/55` schedules
* Fixed conversations not being saved on encrypted Linux home folders with long project paths
* Fixed Ctrl+C and Ctrl+D doing nothing at permission prompts, and CJK text pasted at permission prompts being lost
* Fixed numeric environment variables dropping units (`64k` is now 64000)
* Fixed Stop hooks receiving an earlier turn's reply in `last_assistant_message`
* Fixed `.claude.json` being replaced with defaults on Windows when it was online-only in a cloud drive
* Fixed many VS Code issues: lost queued messages, edits lost when typing in a file Claude is editing, merge conflicts being lost, chat tabs not restoring, and permission prompts ignoring early clicks
* Reverted the 2.1.337 fix for repeated refused requests at a usage limit in cloud sessions, because it could make Claude restart after Stop

-----

## Claude Code changes

### Changed documents

#### [auto-mode-classifier-billing](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/auto-mode-classifier-billing.md) [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing)]

* Classifier requests now count toward token usage unless the API has stopped accepting them. [[line 11](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/auto-mode-classifier-billing.md?plain=1#L11)] [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing#auto-mode-classifier-request-charges)]
* New section "Stop approval prompts behind a gateway". When the API stops accepting fallback classifier requests, you approve each action auto mode would check. The fix is to have your gateway pass the server's checks through and restart Claude Code. [[lines 26-33](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/auto-mode-classifier-billing.md?plain=1#L26-L33)] [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing#stop-approval-prompts-behind-a-gateway)]
* The `CLAUDE_CODE_AUTO_MODE_SERVER=0` workaround is no longer recommended. The doc now says to remove it if set. [[lines 41-43](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/auto-mode-classifier-billing.md?plain=1#L41-L43)] [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing#make-the-session-eligible)]

#### [computer-use](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/computer-use.md) [[Source](https://code.claude.com/docs/en/computer-use)]

* The CLI now requires macOS 14 or later. [[line 7](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/computer-use.md?plain=1#L7)] [[Source](https://code.claude.com/docs/en/computer-use#let-claude-use-your-computer-from-the-cli)]
* Reworked the stop instructions: Esc stops the turn and restores hidden apps, and Ctrl+C is the fallback. The per-turn macOS notifications were removed. [[line 118](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/computer-use.md?plain=1#L118)] [[Source](https://code.claude.com/docs/en/computer-use#stop-at-any-time)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* The auto mode unavailable guidance no longer suggests `CLAUDE_CODE_AUTO_MODE_SERVER=0`, and points `-p` runs to the auto-approve docs. [[line 946](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/errors.md?plain=1#L946)] [[Source](https://code.claude.com/docs/en/errors#the-server-returned-no-safety-verdict)]
* Simplified the guidance for interrupted responses to "reply with `continue`". [[line 839](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/errors.md?plain=1#L839)] [[Source](https://code.claude.com/docs/en/errors#the-response-above-may-be-incomplete)]
* Clarified when a generic spend-limit error appears. [[line 1191](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/errors.md?plain=1#L1191)] [[Source](https://code.claude.com/docs/en/errors#could-not-update-your-spend-limit)]

#### [llm-gateway-protocol](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/llm-gateway-protocol.md) [[Source](https://code.claude.com/docs/en/llm-gateway-protocol)]

* New section on `fallback_check` in `metadata.user_id`. Claude Code adds `"fallback_check":1` to some of its own classifier requests, and the API can reject them with a `400` error code for organizations where it has stopped accepting them. [[lines 298-303](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/llm-gateway-protocol.md?plain=1#L298-L303)] [[Source](https://code.claude.com/docs/en/llm-gateway-protocol#fallback_check-in-metadatauser_id)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* New admin setting, "Always start with the default model and effort level", which Owners can turn on to override other default levels. [[line 692](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/model-config.md?plain=1#L692)] [[Source](https://code.claude.com/docs/en/model-config#adjust-effort-level)]

#### [monitoring-usage](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/monitoring-usage.md) [[Source](https://code.claude.com/docs/en/monitoring-usage)]

* New `delivery.mode` attribute (`mid_turn`) on `user_prompt` events for prompts taken from the queue during a turn. More than one `user_prompt` event can share a `prompt.id`. [[lines 833-846](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/monitoring-usage.md?plain=1#L833-L846)] [[Source](https://code.claude.com/docs/en/monitoring-usage#user-prompt-event)]
* `ttft_ms` is now defined as the time until the first stream event, which comes before the first token. It was added to the API request event. [[line 925](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/monitoring-usage.md?plain=1#L925)] [[Source](https://code.claude.com/docs/en/monitoring-usage#api-request-event)]
* Clarified `tool_input` truncation for nesting and large collections, and which MCP calls produce `tool_result` events. [[line 907](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/monitoring-usage.md?plain=1#L907)] [[Source](https://code.claude.com/docs/en/monitoring-usage#tool-result-event)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* Replaced the `CLAUDE_CODE_AUTO_MODE_SERVER=0` advice with guidance to have your gateway pass server review through. Explained how `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` interacts with it. [[lines 386-388](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/permission-modes.md?plain=1#L386-L388)] [[Source](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)]
* Clarified how sandboxed network access is judged in one review together with the command. [[line 658](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/permission-modes.md?plain=1#L658)] [[Source](https://code.claude.com/docs/en/permission-modes#how-auto-mode-evaluates-actions)]

#### [plugins/components](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/plugins/components.md) [[Source](https://code.claude.com/docs/en/plugins/components)]

* New "Configure a slow language server" section on `startupTimeout`, `requestTimeout` and `maxRestarts` for LSP servers. [[lines 457-463](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/plugins/components.md?plain=1#L457-L463)] [[Source](https://code.claude.com/docs/en/plugins/components#configure-a-slow-language-server)]

#### [plugins/mods/overview](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/plugins/mods/overview.md) [[Source](https://code.claude.com/docs/en/plugins/mods/overview)]

* Built-in mods now appear on a **Built-in** tab in `/plugin` (v2.1.333 and later). The doc also shows how to check that the `cc-plugin-sec-default` guard is loaded. [[lines 77-82](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/plugins/mods/overview.md?plain=1#L77-L82)] [[Source](https://code.claude.com/docs/en/plugins/mods/overview#what-a-mod-can-reach)]

#### [remote-control](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/remote-control.md) [[Source](https://code.claude.com/docs/en/remote-control)]

* Reorganized how to bring back a session. In the desktop app and VS Code, run `/remote-control` to reattach. In the terminal, use `--continue` or `--resume`, and run `/remote-control` in a second terminal to move Remote Control there. [[lines 235-240](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/remote-control.md?plain=1#L235-L240)] [[Source](https://code.claude.com/docs/en/remote-control#resume-sessions-after-stopping-the-server)]

#### [ship-command](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/ship-command.md) [[Source](https://code.claude.com/docs/en/ship-command)]

* `/ship` watches now work on native Windows with Git for Windows and Claude Code v2.1.339 or later. [[lines 48-58](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/ship-command.md?plain=1#L48-L58)] [[Source](https://code.claude.com/docs/en/ship-command#prerequisites-for-ship-and-steward)]
* `Bash(git push *)` ask rules now also apply to forms such as `git -c ... push`. Rules are checked at the start of each turn, and the watch waits for your answer when one prompts. [[lines 266-267](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/ship-command.md?plain=1#L266-L267)] [[Source](https://code.claude.com/docs/en/ship-command#permission-rules-and-hooks-that-apply-to-ship-and-steward)]

#### [ship-command-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/ship-command-troubleshooting.md) [[Source](https://code.claude.com/docs/en/ship-command-troubleshooting)]

* New "Save a git sign-in for a watch" section covering `terminal prompts disabled` and `Cannot prompt because user interactivity has been disabled`, with `gh auth setup-git` and credential helper steps. [[lines 217-229](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/ship-command-troubleshooting.md?plain=1#L217-L229)] [[Source](https://code.claude.com/docs/en/ship-command-troubleshooting#messages-during-a-watch)]
* New watch messages (`has stalled`, `is waiting. Claude's last turn`) and updated stop-reason guidance. [[lines 176-190](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/ship-command-troubleshooting.md?plain=1#L176-L190)] [[Source](https://code.claude.com/docs/en/ship-command-troubleshooting#a-watch-stopped)]
* Native Windows is no longer a blanket "no watch" case. It needs Git for Windows and v2.1.339 or later. [[line 161](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/ship-command-troubleshooting.md?plain=1#L161)] [[Source](https://code.claude.com/docs/en/ship-command-troubleshooting#cases-where-no-watch-can-start)]

#### [tools-reference](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/tools-reference.md) [[Source](https://code.claude.com/docs/en/tools-reference)]

* The `/feedback` queue review now offers "Send feedback, report only" or "Send feedback with transcript" instead of a `yes`/`no` transcript toggle. The report also includes metadata such as the session ID. [[lines 592-605](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/tools-reference.md?plain=1#L592-L605)] [[Source](https://code.claude.com/docs/en/tools-reference#review-and-edit-a-draft)]

#### [vs-code](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/vs-code.md) [[Source](https://code.claude.com/docs/en/vs-code)]

* The session history **Web** tab is now the **Cloud** tab (before v2.1.333, Web). [[lines 338-352](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/vs-code.md?plain=1#L338-L352)] [[Source](https://code.claude.com/docs/en/vs-code#resume-cloud-sessions-from-claudeai)]
* Command menu items are no longer grouped by section names such as Customize or Context. [[lines 154-178](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/vs-code.md?plain=1#L154-L178)] [[Source](https://code.claude.com/docs/en/vs-code#use-the-prompt-box)]
* Rewrote the TLS-inspecting proxy troubleshooting for dictation and the Cloud tab with new error messages and retry steps. [[lines 1128-1165](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/claude-code/vs-code.md?plain=1#L1128-L1165)] [[Source](https://code.claude.com/docs/en/vs-code#dictation-or-the-cloud-tab-fails-behind-a-tls-inspecting-proxy)]

-----

## API changes

### Changed documents

#### [api/beta/organization/workspaces](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/api/beta/organization/workspaces.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/workspaces)]

* The List Workspaces endpoint gets a `user_profile_ids` filter (up to 10 IDs, not usable with `before_id`). The same change appears in the non-beta workspaces docs and the SDK reference pages. [[lines 50-55](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/api/beta/organization/workspaces.md?plain=1#L50-L55)] [[Source](https://platform.claude.com/docs/en/api/beta/organization/workspaces#query-parameters)]
* A user profile attached to a Workspace can't be deleted until every Workspace that has it is archived. This replaces "only deleting the user profile clears it". [[line 677](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/api/beta/organization/workspaces.md?plain=1#L677)] [[Source](https://platform.claude.com/docs/en/api/beta/organization/workspaces#body-parameters)]

#### [managed-agents/self-hosted/agent-identity](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/agent-identity.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/agent-identity)]

* Receivers should accept an agent's tokens before the agent starts sending them. [[line 19](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/agent-identity.md?plain=1#L19)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/agent-identity#agent-identity)]
* New rules for changing the signing key: planned rotation, a leaked key, what receivers must do, and rollbacks. [[lines 71-80](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/agent-identity.md?plain=1#L71-L80)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/agent-identity#set-up-the-issuer)]
* Receivers must check that an access rule allows the `agent_id`, and subagents need rules for their own IDs. [[line 129](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/agent-identity.md?plain=1#L129)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/agent-identity#what-the-receiver-checks)]

#### [managed-agents/self-hosted/configuration-reference](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/configuration-reference.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/configuration-reference)]

* New "Apply a change to the settings file" section with restart and verification steps for Docker Compose and Kubernetes, including a warning that `helm upgrade` can drop values you leave out. [[lines 24-38](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/configuration-reference.md?plain=1#L24-L38)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/configuration-reference#apply-a-change-to-the-settings-file)]
* Warning against setting an environment variable for a setting that belongs in the settings file. [[line 41](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/configuration-reference.md?plain=1#L41)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/configuration-reference#pass-a-credential-to-the-compose-stack)]
* Expanded the `published_key_files` and `jwks_uri` descriptions for key rotation. [[lines 227-229](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/configuration-reference.md?plain=1#L227-L229)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/configuration-reference#agent-identity)]

#### [managed-agents/self-hosted/differences](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/differences.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/differences)]

* Two new differences. A new session that can't connect to an MCP server can stay without its tools. Archiving a vault or credential can leave the secret in the database or secret manager, so delete it instead. [[lines 45-46](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/differences.md?plain=1#L45-L46)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/differences#features-that-behave-differently)]

#### [managed-agents/self-hosted/upgrade](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/upgrade.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/upgrade)]

* Backup steps now warn that `age` overwrites an earlier backup with the same name after `-o`, and this applies to every upgrade except a patch. [[lines 78-113](https://github.com/gpambrozio/ClaudeDocs/blob/ae90677b40c38134c3566016643deb8ee22033a3/docs-md/api/managed-agents/self-hosted/upgrade.md?plain=1#L78-L113)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/upgrade#upgrade-on-kubernetes)]
