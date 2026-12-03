# [Claude docs changes for December 3rd, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/ec91660a47c2af601e4e3f2ebb39e23c632baa83) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/ec91660a47c2af601e4e3f2ebb39e23c632baa83)]

## Executive Summary
- Claude Code 2.1.335 adds `claude mcp add --web`, an `Interrupt` hook event, `/access`, `/claude-api harness-audit`, `/desktop` on Linux, and click-to-view for file paths in fullscreen.
- The hooks docs now spell out how exit codes and stdout combine, and `Stop` and `SubagentStop` hooks can use `additionalContext` to keep Claude working.
- Server-managed settings can restore earlier versions of a group configuration. Managed-settings docs add a table of per-session overrides and the keys that limit them.
- The VS Code docs add the "new look" (`claudeCode.newLook`), Mermaid diagram rendering and plan-mode restore on resume. Agent view docs describe the `←` shortcut for backgrounding a session.
- API docs: preserved-thinking prefix checks now depend on the model rather than the account's creation date. Claude Managed Agents on Amazon Bedrock is now labeled beta.

## New Claude Code versions

### [2.1.335](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/versions/2.1.335.md)

#### New features

* Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from the terminal (paid plans)
* Added Tab completion for `/model`, `/effort`, `/mcp`, `/advisor`, `/tui` and `/color` arguments
* Added click to view: in fullscreen mode, click a file path in a reply or tool row to see the file beside the chat
* Cloud sessions can now load the plugins and mods in a repository's `.claude/skills`
* Added finishing sign-in to an organization's gateway through its identity provider from `/login`, over SSH or with no display
* Added `/desktop` and `claude --desktop` on Linux
* Added `/claude-api harness-audit` to find agent harness code written for older models and propose fixes as a diff
* Mods can call `on()` inside their `session.start` hook, and the `session.stop` event now carries `source` and `via`
* Added `requiredByOrganization` to `claude plugin list --json`
* Added an `Interrupt` hook event that fires when a turn is interrupted and says who stopped it
* Added `/access` to view the verification programs your claude.ai account is in
* Windows: added the `disableWindowsBashCommandSplit` managed setting
* VS Code: added a Switch model button, the `claudeCode.openSessionsInActiveGroup` setting and a Reload window button

#### Existing feature improvements

* `/claude-api prompt-audit` flags more anti-patterns (broad ask-first rules, always-delegate instructions)
* The "Autocompact is thrashing" error names instruction files such as CLAUDE.md when they take up most of the context
* `/usage` reads each limit once for screen readers
* Sessions whose host app is disconnected tell Claude the app's tools can't run
* Computer use on macOS follows newer safety rules, and approvals expire after 2 hours without use (24 hours after approval)
* With "Allow local MCP servers" off, Enterprise Admin Console organizations now stop local MCP servers unless an admin allowlist names them
* `ssh.bitbucket.org` is treated as Bitbucket Cloud. Update self-hosted runners that use `--git-ssh-rewrite` before users' CLIs update.
* Subagent progress summaries on Bedrock (Mantle) and Claude Platform on AWS use far fewer tokens
* `/mcp enable` and `/mcp disable` with no server name open the MCP screen
* VS Code: sessions in plan mode reopen in plan mode, the mode menu says "Accept edits", and the Windows shortcuts are now Alt+Y and Shift+Alt+Y

#### Major bug fixes

* Fixed self-hosted runners reporting archived sessions as failed
* Fixed `/import` destroying a non-UTF-8 `CLAUDE.md`
* Fixed `~/.claude.json` being reset at startup after a drive I/O error
* Fixed `forceLoginOrgUUID` rejecting its own organization when the ID is in capital letters
* Fixed a reply stopped at a permission prompt running again after a cloud or Remote Control session restarted
* Fixed MCP servers with five-minute OAuth tokens refreshing before every request
* Fixed `/exit` hiding turns made in another terminal and leaving an empty conversation behind
* Fixed worktree-isolated agents sometimes failing with "failed to read commondir"
* Fixed a stopped `claude -p` run losing the result of a running command on SIGTERM
* Windows: long Bash commands now reach Git Bash whole or are refused with a message

-----

## Claude Code changes

### Changed documents

#### [agent-teams](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/agent-teams.md) [[Source](https://code.claude.com/docs/en/agent-teams)]

* The team config directory is removed when the lead's session exits normally. [[line 264](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/agent-teams.md?plain=1#L264)] [[Source](https://code.claude.com/docs/en/agent-teams#architecture)]
* New steps for ending leftover teammate panes in tmux, including the `claude-swarm` session on a separate tmux server. [[lines 494-521](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/agent-teams.md?plain=1#L494-L521)] [[Source](https://code.claude.com/docs/en/agent-teams#orphaned-tmux-sessions)]

#### [agent-view](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/agent-view.md) [[Source](https://code.claude.com/docs/en/agent-view)]

* Rewrote the section on pressing `←` to move a session to the background. It covers the ten-second wait for running tools, `Esc` to undo, and the work that stops when a session moves (foreground shell commands, foreground subagents, pending prompts). [[lines 260-278](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/agent-view.md?plain=1#L260-L278)] [[Source](https://code.claude.com/docs/en/agent-view#switch-sessions-without-leaving-the-terminal)]
* The shortcut can be turned off with the `leftArrowOpensAgents` setting. [[line 278](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/agent-view.md?plain=1#L278)] [[Source](https://code.claude.com/docs/en/agent-view#switch-sessions-without-leaving-the-terminal)]
* `/mcp` and `/install-github-app` sent to a background session need you to attach to it first. [[line 240](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/agent-view.md?plain=1#L240)] [[Source](https://code.claude.com/docs/en/agent-view#attach-to-a-session)]
* Clearing worktree directories that sit outside git repositories or are managed by `WorktreeCreate` hooks. [[line 630](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/agent-view.md?plain=1#L630)] [[Source](https://code.claude.com/docs/en/agent-view#resolve-a-files-that-werent-checked-against-a-repository-message)]

#### [commands](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/commands.md) [[Source](https://code.claude.com/docs/en/commands)]

* Added `/access`, `/artifact-capabilities` and `/artifact-diagramming`, and `/desktop` (now on Linux). [[lines 46-81](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/commands.md?plain=1#L46-L81)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]
* Added the `harness-audit` subcommand to `/claude-api`, a `/focus` entry, and an updated `/mcp` entry with `enable` and `disable` taking a server name or `all`. [[lines 63-107](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/commands.md?plain=1#L63-L107)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]
* Note that some commands don't appear for every plan or platform. [[line 42](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/commands.md?plain=1#L42)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* Clarified exit codes combined with stdout, including that a `PreToolUse` hook exiting 1 with valid JSON can still decide the outcome. Added a table of outcomes, and a note that `exit 2` is needed to enforce policy. [[lines 805-831](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L805-L831)] [[Source](https://code.claude.com/docs/en/hooks#exit-code-output)]
* Reworked the `hook failed` notice examples, with debug logging for cut-off stderr and `onFailure: "block"`. [[lines 880-902](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L880-L902)] [[Source](https://code.claude.com/docs/en/hooks#other-exit-codes)]
* `SessionStart` supports `command` and `mcp_tool` hooks. A prompt is sent after synchronous hooks finish, but plugin hooks that load late may miss it. [[lines 1291-1307](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L1291-L1307)] [[Source](https://code.claude.com/docs/en/hooks#sessionstart)]
* `Stop` hooks can return `hookSpecificOutput.additionalContext` to give Claude one more instruction. `SubagentStop` hooks can keep a subagent running. [[lines 2815-2817](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L2815-L2817), [lines 3014-3027](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L3014-L3027)]
* Added `createdFiles` and `deletedFiles` to the files-changed input fields, and `task_id` to the `TaskCreated` and `TaskCompleted` inputs. [[lines 1933](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L1933), [2835](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L2835)]
* Documented `Notification` timing: `permission_prompt` after about six seconds, `idle_prompt` after about 60 seconds. [[lines 2676-2684](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L2676-L2684)] [[Source](https://code.claude.com/docs/en/hooks#notification)]
* Prompt hooks can set `impossible: true` to let the stop proceed. Over-limit hook output is saved to a file with a preview. [[line 4185](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L4185), [line 1101](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/hooks.md?plain=1#L1101)]

#### [managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/managed-settings.md) [[Source](https://code.claude.com/docs/en/managed-settings)]

* New table of managed keys that developers can override per session (`model`, `fallbackModel`, `permissions.defaultMode`, `effortLevel`, `autoCompactWindow`) and the key that limits each. [[lines 280-294](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/managed-settings.md?plain=1#L280-L294)] [[Source](https://code.claude.com/docs/en/managed-settings#what-a-developer-can-change)]
* Clarified how `"merge"` combines keys, and that the local MCP server lock applies only when a managed source supplies `allowedMcpServers`. [[lines 172-222](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/managed-settings.md?plain=1#L172-L222)] [[Source](https://code.claude.com/docs/en/managed-settings#keys-read-from-every-admin-source)]

#### [server-managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/server-managed-settings.md) [[Source](https://code.claude.com/docs/en/server-managed-settings)]

* New section on restoring an earlier version of a group configuration from the Advanced tab. [[lines 150-169](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/server-managed-settings.md?plain=1#L150-L169)] [[Source](https://code.claude.com/docs/en/server-managed-settings#restore-an-earlier-version-of-a-group-configuration)]
* Clarified what happens when the settings fetch fails, and that server-delivered keys come from the cache. Set the key in endpoint-managed settings for a stronger guarantee. [[lines 256-336](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/server-managed-settings.md?plain=1#L256-L336)] [[Source](https://code.claude.com/docs/en/server-managed-settings#fetch-and-caching-behavior)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* Added `disableWindowsBashCommandSplit` and `sandbox.filesystem.allowManagedReadPathsOnly`. [[line 91](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/settings-reference.md?plain=1#L91), [line 194](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/settings-reference.md?plain=1#L194)]
* `"exact"` model matching for `availableModels` entries. [[line 339](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/settings-reference.md?plain=1#L339)] [[Source](https://code.claude.com/docs/en/settings-reference#availablemodelsmatch)]
* `disableBypassPermissionsMode` now takes precedence over `--dangerously-skip-permissions`. [[lines 1233-1238](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/settings-reference.md?plain=1#L1233-L1238)] [[Source](https://code.claude.com/docs/en/settings-reference#permissionsdisablebypasspermissionsmode)]
* The auto-compact window can be changed from `/config`, and `effortLevel` can be set in project, local and managed settings. [[line 2357](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/settings-reference.md?plain=1#L2357), [line 401](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/settings-reference.md?plain=1#L401)]

#### [skills](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/skills.md) [[Source](https://code.claude.com/docs/en/skills)]

* Added the `harness-audit` subcommand of the bundled `/claude-api` skill. [[line 92](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/skills.md?plain=1#L92)] [[Source](https://code.claude.com/docs/en/skills#work-on-claude-api-projects)]
* Nested skills don't load while the sandbox is on. [[line 184](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/skills.md?plain=1#L184)] [[Source](https://code.claude.com/docs/en/skills#load-skills-in-monorepos-and-subdirectories)]
* The `anthropic-skills` namespace is reserved for skills synced from claude.ai, with new rules on `allowed-tools` and `!` commands in synced skills. [[lines 303-325](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/skills.md?plain=1#L303-L325)] [[Source](https://code.claude.com/docs/en/skills#names-reserved-for-synced-skills)]
* `allowManagedPermissionRulesOnly` makes Claude Code ignore `allowed-tools` in project and personal skills. [[line 668](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/skills.md?plain=1#L668)] [[Source](https://code.claude.com/docs/en/skills#when-only-managed-permission-rules-apply)]

#### [vs-code](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/vs-code.md) [[Source](https://code.claude.com/docs/en/vs-code)]

* New section on turning the new look on or off (requires v2.1.333 or later). [[line 420](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/vs-code.md?plain=1#L420)] [[Source](https://code.claude.com/docs/en/vs-code#turn-the-new-look-on-or-off)]
* New section on Mermaid diagrams in responses, shown in the new look. [[line 283](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/vs-code.md?plain=1#L283)] [[Source](https://code.claude.com/docs/en/vs-code#mermaid-diagrams-in-responses)]
* Resumed sessions restore plan mode, and archived sessions can be restored one at a time or all at once. [[lines 301-308](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/vs-code.md?plain=1#L301-L308)] [[Source](https://code.claude.com/docs/en/vs-code#resume-past-conversations)]
* Added the Console-account sign-in option and the "Accept edits" mode description. [[line 75](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/vs-code.md?plain=1#L75), [line 132](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/claude-code/vs-code.md?plain=1#L132)]

Many other Claude Code pages received small wording and cross-reference edits that are not listed here. These include the approvals pages, the plugins pages (`plugins/org`, `plugins/dependencies`, `plugins/troubleshooting`), `claude-code-on-the-web`, `cloud-environments`, `desktop`, `errors` and `permissions`.

-----

## API changes

### Changed documents

#### [preserved-thinking](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/build-with-claude/preserved-thinking.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)]

* The Amazon Bedrock feature availability row now also lists Claude Fable 5.1 and Claude Mythos 5.1. [[line 153](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/build-with-claude/preserved-thinking.md?plain=1#L153)] [[Source](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking#messages-api)]

#### [preserved-thinking/prefix-checks](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/build-with-claude/preserved-thinking/prefix-checks.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks)]

* The outcome of a failed prefix check now depends on the model alone, not on whether the account was created before or after August 31, 2026. Fable 5.2, Mythos 5.2 and Mythos 5.1 always return a 400 error. Fable 5.1, Opus 5.5, Sonnet 5.5 and Haiku 5.5 may or may not. [[lines 72-97](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/build-with-claude/preserved-thinking/prefix-checks.md?plain=1#L72-L97)] [[Source](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks#what-each-model-does-when-the-prefix-check-fails)]
* The test for which case a request gets is reframed as a result for that one request only, so code should handle both cases. Message Batches items with `prefix_mismatch_behavior` unset get no error, and the API can drop the failing blocks. [[lines 422-433](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/build-with-claude/preserved-thinking/prefix-checks.md?plain=1#L422-L433)] [[Source](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks#check-which-case-you-get)]

#### [managed-agents/amazon-bedrock](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/managed-agents/amazon-bedrock.md) [[Source](https://platform.claude.com/docs/en/managed-agents/amazon-bedrock)]

* Claude Managed Agents on Amazon Bedrock is now described as beta, and the links point to AWS's dedicated Managed Agents guide. [[lines 9-15](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/managed-agents/amazon-bedrock.md?plain=1#L9-L15)] [[Source](https://platform.claude.com/docs/en/managed-agents/amazon-bedrock#amazon-bedrock)]

#### [enterprise-frontier-safeguards/setup-console](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/manage-claude/enterprise-frontier-safeguards/setup-console.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console)]

* Removed the requirement to create a new workspace for Legacy ZDR organizations. An existing Legacy ZDR workspace can now get a bucket, and Anthropic retains no more of its data than on Legacy ZDR until the selection takes effect. The Console's **Ineligible** badge tooltip explains why. [[lines 126-137](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/manage-claude/enterprise-frontier-safeguards/setup-console.md?plain=1#L126-L137)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/setup-console#3-turn-on-efs-for-a-workspace)]

#### [enterprise-frontier-safeguards/external-storage](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage)]

* The `storage_not_ready` 503 guidance now covers any workspace that starts using your bucket. [[line 881](https://github.com/gpambrozio/ClaudeDocs/blob/ec91660a47c2af601e4e3f2ebb39e23c632baa83/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md?plain=1#L881)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage#confirm-that-the-change-took-effect)]
