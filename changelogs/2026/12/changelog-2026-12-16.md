# [Claude docs changes for December 16th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/57851f726918b1c088b5ba434936c264c73c246d) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/57851f726918b1c088b5ba434936c264c73c246d)]

## Executive Summary
- Claude Code 2.1.348 adds `attachments` to `UserPromptSubmit` hooks, keyboard text selection and link opening in fullscreen mode, and `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` for `claude -p`. It also fixes many auto mode, session resume and rewind problems.
- Claude Desktop SSH sessions now have their own three pages (setup, admin, troubleshooting). New managed settings `sshConfigs`, `sshHostAllowlist` and `sshHostCommands` let administrators control them.
- Claude Code docs add MCP events (subscribing to events pushed by an MCP server), a `/plan` sidebar, and a `/buddy` virtual pet.
- Self-hosted Claude Managed Agents gets a large documentation expansion: git repositories, MCP servers, web tools, backup restore, rollback, troubleshooting, and upgrade special cases.
- API tracing (OpenTelemetry) now covers the advisor tool, Managed Agents compactions, the OpenAI-compatible endpoint, and MCP calls. It is also available on Claude Models on Google Cloud (Anthropic managed).

## New Claude Code versions

### [2.1.348](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/versions/2.1.348.md)

#### New features

* Added `attachments` to the input of `UserPromptSubmit` hooks: the images and documents sent with the prompt, with a file path for each image
* Added keys to select text and open links in fullscreen mode: `Shift+Left` at an empty prompt shows a cursor to select from, and `Ctrl+]` opens the link under it
* Added `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`: `claude -p` restores a damaged `~/.claude.json` from its newest good backup instead of exiting
* Added a stderr warning when `claude -p` continues although a managed hook couldn't run, timed out or returned invalid JSON
* Added a note field to permission prompts in screen reader mode
* Windows: Added a check that refuses an `rm` of your home folder typed directly in a Git Bash command
* [VSCode] Files that Claude changes with Bash commands in auto or bypass permissions mode now appear in Review Session Changes (Git repositories only)
* [Claude Code on the web] Added a Copy conversation button and `/memory` in some cloud sessions
* Self-hosted runner: Added orchestrator metrics showing when every `spawn-runner` hook slot is busy, and failures that could not be reported to Anthropic

#### Existing feature improvements

* Improved the prompt after auto mode blocks a command: commands with pipes or `&&` can now be allowed for the session
* Improved `claude -p` and `dontAsk` mode: when a rule allows a program but not through `xargs`, Claude runs the program directly
* Improved startup time of sessions with many plugin skills
* Improved Remote Control and cloud sessions on desktop and web: they show how far the branch is behind its base and when its pull request has new commits
* Improved the contrast of gray text and of colored words in the light themes
* Changed `/code-review` on Opus 5.5 and Fable below max effort to look for missed bugs and hide minor findings; `--include-nits` or `--include-pre-existing` shows them
* Changed auto memory so `MEMORY.md` is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`
* Changed VS Code and `claude -p` to stop before a Claude plan's chat continues on a Console API key; use `/fork`, `--fork-session` or `--allow-account-switch`
* Changed OpenTelemetry data, when signed in to Claude, to name third-party plugins and their skills; set `OTEL_LOG_TOOL_DETAILS=0` to keep names out
* Changed the Artifact tool to publish pages and files of up to 23 MiB
* Changed `ui.offer` in mods to also fire before a prompt suggestion is generated
* Self-hosted runner (breaking): `--nested-model-access` behaves as in 2.1.346, and git reads without workspace trust skip most clone filters and have stricter wrapper requirements
* [VSCode] New look: your messages are bubbles on the right; signing out now also turns off Remote Control in open chats

#### Major bug fixes

* Fixed several auto mode problems: blocking steps of an approved plan, refusing first edits to files such as `package.json`, and refusing harmless Bash commands
* Fixed regressions from 2.1.347: HTTP MCP servers losing tools after a network blip, and every message failing behind gateways that refuse a new beta header with a 403
* Fixed Claude restarting background commands, agents, monitors or MCP calls that you had stopped, after a restart or session reopen
* Fixed Claude removing passwords and codes from auto memory after you asked it to remember them (sessions started on 2.1.341–2.1.346)
* Fixed a session resumed right after a compaction overwriting file backups, so rewinding restored the wrong text
* Fixed rewinds in cloud and `claude remote-control` sessions coming undone or being reported as done without being saved
* Fixed Claude signing you out of the GitHub CLI by stopping a `gh` call mid token renewal
* Fixed plugin marketplace updates deleting unpushed local changes; they now go to `~/.claude/plugins/.trash`
* Fixed a symlinked `.git/hooks` or settings file being deleted after a sandboxed command on macOS and Linux
* Fixed `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` not limiting parallel tool calls
* Fixed an unknown command starting shells until memory ran out on Fedora without `gettext`
* Fixed dated model IDs failing on Microsoft Foundry and `anthropic-user-profile-id` having no effect on Amazon Bedrock

-----

## Claude Code changes

### New Documents

#### [buddy](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/buddy.md) [[Source](https://code.claude.com/docs/en/buddy)]

Explains `/buddy`, a virtual pet that sits beside the message box and comments on your work. It can be hatched from December 15 through January 3 UTC. It covers requirements (Pro, Max or Ultra plan; v2.1.347+; fullscreen mode), how to hatch and turn off the buddy, and what Claude Code sends for it. Its comments don't count toward usage limits.

#### [desktop-ssh-admin](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/desktop-ssh-admin.md) [[Source](https://code.claude.com/docs/en/desktop-ssh-admin)]

Administrator guide for Claude Desktop SSH sessions. It covers restricting which hosts Desktop can connect to (`sshHostAllowlist`), pre-configuring saved connections for a team (`sshConfigs`, `sshHostCommands`), enforcing hooks on the remote machine through managed settings, Windows remote machine differences, and what Desktop installs and runs remotely.

#### [desktop-ssh-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/desktop-ssh-troubleshooting.md) [[Source](https://code.claude.com/docs/en/desktop-ssh-troubleshooting)]

Lookup guide for SSH connection failures and stopped sessions in Claude Desktop. Find the message Desktop shows, then follow the steps for that cause, including `Blocked by policy` errors.

#### [desktop-ssh](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/desktop-ssh.md) [[Source](https://code.claude.com/docs/en/desktop-ssh)]

Moves SSH session documentation out of the Desktop page. It describes running Claude Code on a remote machine such as a dev box or cloud VM from Claude Desktop, the remote machine requirements (platform, SFTP-enabled SSH server), and how to leave a task running there.

### Changed documents

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* Large reduction (about 1,800 lines) as SSH session content moved to the new `desktop-ssh*` pages. [[line 75](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/desktop.md?plain=1#L75)] [[Source](https://code.claude.com/docs/en/desktop#talk-to-claude-in-a-voice-call)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* New variables: `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`, `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`, `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS`, `CLAUDE_CODE_IMAGE_THUMBNAILS`, `CLAUDE_CODE_DISABLE_BG_EXIT_HANDOFF`, `CLAUDE_CODE_SKIP_FOUNDRY_AUTH`, `CLAUDE_CODE_RESUME_INTERRUPTED_TURN_MAX_AGE_MS`, `CLAUDE_GATEWAY_KEY_EXCHANGES`, `DISABLE_DOCTOR_COMMAND`, `MCP_DISCOVERY_CACHE_TTL_S`. [[lines 257-495](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/env-vars.md?plain=1#L257-L495)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* New renderer variables `CLAUDE_CODE_NEW_RENDERER`, `CLAUDE_CODE_NEW_PAINTER` and `CLAUDE_CODE_NEW_VIRTUAL_LIST` for opting in or out of the rewritten terminal renderer. [[lines 371-373](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/env-vars.md?plain=1#L371-L373)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* Byte and stream idle watchdog variables clarified. [[lines 479-481](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/env-vars.md?plain=1#L479-L481)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* New error entries: auto mode safety check on a too-long conversation, MCP sign-in revocation failures, proxy answering in place of the server, `INVALID_PURPOSE`, `MCP tools exceed the API's limit`, Cyber Verification Program retention, config backup restore, and non-HTTPS MCP token endpoints. [[lines 56-339](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/errors.md?plain=1#L56-L339)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]

#### [fullscreen](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/fullscreen.md) [[Source](https://code.claude.com/docs/en/fullscreen)]

* Added Shift-click and Shift+arrow ways to select text without dragging. [[lines 118-119](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/fullscreen.md?plain=1#L118-L119)] [[Source](https://code.claude.com/docs/en/fullscreen#use-the-mouse)]

#### [hipaa-setup](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/hipaa-setup.md) [[Source](https://code.claude.com/docs/en/hipaa-setup)]

* Applying the configuration now also turns off the built-in GitHub integration and network egress (unless terms were accepted). The post-setup checklist grew to eight steps, including linking a GitHub organization and reviewing network egress. [[lines 241-294](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/hipaa-setup.md?plain=1#L241-L294)] [[Source](https://code.claude.com/docs/en/hipaa-setup#what-applying-the-unified-configuration-changes)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* `InstructionsLoaded` matcher examples against `load_reason`. [[line 1526](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/hooks.md?plain=1#L1526)] [[Source](https://code.claude.com/docs/en/hooks#instructionsloaded)]
* `UserPromptSubmit` receives an `attachments` array (v2.1.348+) and the raw typed line for skills and commands; blocking the prompt also prevents `!` command injection. [[lines 1589-1604](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/hooks.md?plain=1#L1589-L1604)] [[Source](https://code.claude.com/docs/en/hooks#userpromptsubmit-input)]
* `ExitPlanMode` hooks don't fire when `/plan` opens a sidebar. [[line 2125](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/hooks.md?plain=1#L2125)] [[Source](https://code.claude.com/docs/en/hooks#exitplanmode)]
* `permissionDecisionReason` behavior for `"ask"` and for denials in `-p` runs. [[line 2136](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/hooks.md?plain=1#L2136)] [[Source](https://code.claude.com/docs/en/hooks#pretooluse-decision-control)]

#### [keybindings](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/keybindings.md) [[Source](https://code.claude.com/docs/en/keybindings)]

* New scroll-context actions `selection:extendLeft` (Shift+Left, shows a cursor) and `selection:openLink` (Ctrl+]). [[lines 513-519](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/keybindings.md?plain=1#L513-L519)] [[Source](https://code.claude.com/docs/en/keybindings#scroll-actions)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* New section on subscribing to MCP events (public beta, v2.1.345+): requirements, prompt-injection warning, and setup. [[lines 467-505](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/mcp.md?plain=1#L467-L505)] [[Source](https://code.claude.com/docs/en/mcp#subscribe-to-events-from-an-mcp-server)]
* MCP OAuth credentials are sent only to HTTPS or localhost token endpoints. [[line 368](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/mcp.md?plain=1#L368)] [[Source](https://code.claude.com/docs/en/mcp#mcp-client-runtimes)]
* WebSocket servers don't support OAuth, `--transport` or MCP events. [[line 164](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/mcp.md?plain=1#L164)] [[Source](https://code.claude.com/docs/en/mcp#option-4-add-a-remote-websocket-server)]

#### [memory](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/memory.md) [[Source](https://code.claude.com/docs/en/memory)]

* With `CLAUDE_CONFIG_DIR` set, user `CLAUDE.md` and rules live under that directory; from v2.1.347, files in `~/.claude` can stop loading unless imported with `@~/.claude/CLAUDE.md`. [[lines 70-612](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/memory.md?plain=1#L70-L612)] [[Source](https://code.claude.com/docs/en/memory#choose-where-to-put-claudemd-files)]
* On Windows, import paths must use forward slashes. [[line 118](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/memory.md?plain=1#L118)] [[Source](https://code.claude.com/docs/en/memory#import-additional-files)]

#### [monitoring-usage](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/monitoring-usage.md) [[Source](https://code.claude.com/docs/en/monitoring-usage)]

* Tool spans now have permission-wait and execution child spans, and a new "Span IDs on events" section explains joining events to spans. [[lines 249-280](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/monitoring-usage.md?plain=1#L249-L280)] [[Source](https://code.claude.com/docs/en/monitoring-usage#span-hierarchy)]
* Identifying the remote host of Desktop SSH sessions with `OTEL_RESOURCE_INCLUDE_HOST`. [[line 517](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/monitoring-usage.md?plain=1#L517)] [[Source](https://code.claude.com/docs/en/monitoring-usage#attribute-telemetry-to-desktop-ssh-sessions)]
* New section on adding user identity to API key and cloud provider sessions. [[line 1738](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/monitoring-usage.md?plain=1#L1738)] [[Source](https://code.claude.com/docs/en/monitoring-usage#add-user-identity-to-api-key-and-cloud-provider-sessions)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* New "Plan in a sidebar" section: `/plan` can open the plan in a sidebar (v2.1.346+, fullscreen, 110+ columns). It covers commenting on lines, staying in the current permission mode, and turning the sidebar off with the `cc-plugin-plan` mod. [[lines 338-352](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/permission-modes.md?plain=1#L338-L352)] [[Source](https://code.claude.com/docs/en/permission-modes#plan-in-a-sidebar)]
* Subscriptions to MCP events are never auto-approved. [[line 52](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/permission-modes.md?plain=1#L52)] [[Source](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves)]
* `Shift+Tab` cycle order from auto mode clarified. [[lines 186-199](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/permission-modes.md?plain=1#L186-L199)] [[Source](https://code.claude.com/docs/en/permission-modes#switch-permission-modes)]

#### [remote-control](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/remote-control.md) [[Source](https://code.claude.com/docs/en/remote-control)]

* Trusted Devices: new "Device-bound sign-ins" section (DBSC), revoking lost or stolen devices, and admin "Sign out everywhere". [[lines 288-344](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/remote-control.md?plain=1#L288-L344)] [[Source](https://code.claude.com/docs/en/remote-control#trusted-devices)]
* Remote Control doesn't reconnect by itself after an organization re-allows it. [[line 524](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/remote-control.md?plain=1#L524)] [[Source](https://code.claude.com/docs/en/remote-control#remote-control-was-turned-off-by-your-organizations-policy)]

#### [self-hosted-environments-deploy](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/self-hosted-environments-deploy.md) [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy)]

* New "Prepare your runners for a Claude Code update" checklist (certificates, unsaved work, cloud settings, blocking hooks, wrapper scripts). [[line 763](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/self-hosted-environments-deploy.md?plain=1#L763)] [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy#prepare-your-runners-for-a-claude-code-update)]
* New "Update runners for auto mode" section as auto mode checks move to the server. [[line 788](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/self-hosted-environments-deploy.md?plain=1#L788)] [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy#update-runners-for-auto-mode)]
* Advice to keep the environment secret off session-running hosts. [[line 35](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/self-hosted-environments-deploy.md?plain=1#L35)] [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy#harden-your-deployment)]

#### [setup](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/setup.md) [[Source](https://code.claude.com/docs/en/setup)]

* New section on allowlisting Claude Code in macOS endpoint security software by Team ID and signing identifier. [[line 603](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/setup.md?plain=1#L603)] [[Source](https://code.claude.com/docs/en/setup#allowlist-claude-code-in-macos-endpoint-security-software)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* New keys: `allowNestedModelAccessUnderForceLogin`, `sshConfigs`, `sshHostAllowlist`, `sshHostCommands`, and `worktree.location`. [[lines 42-287](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/settings-reference.md?plain=1#L42-L287)] [[Source](https://code.claude.com/docs/en/settings-reference#settings-index)]
* Output style changes apply from the next message; sandbox `denyRead` wildcard directory matching and `allowRead` examples; announcements shown at random. [[lines 721-2874](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/settings-reference.md?plain=1#L721)] [[Source](https://code.claude.com/docs/en/settings-reference#outputstyle)]

#### [skills](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/skills.md) [[Source](https://code.claude.com/docs/en/skills)]

* Rewrote how skills synced from claude.ai behave in the terminal, including running one with the same name as another command via its full name (e.g. `/anthropic-skills:pdf`). [[lines 239-303](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/skills.md?plain=1#L239-L303)] [[Source](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name)]
* Deleted skill folders can be found in `~/.claude/skills/.trash/`. [[line 1104](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/skills.md?plain=1#L1104)] [[Source](https://code.claude.com/docs/en/skills#personal-skills-disappeared)]

#### [tools-reference](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/tools-reference.md) [[Source](https://code.claude.com/docs/en/tools-reference)]

* Tool table reorganized, with `EnterPlanMode` now mentioning the plan sidebar. [[lines 25-84](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/claude-code/tools-reference.md?plain=1#L25-L84)] [[Source](https://code.claude.com/docs/en/tools-reference#tools-reference)]

-----

## API changes

### New Documents

#### [attestation-retention](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/compliance-security-posture/attestation-retention.md) [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-security-posture/attestation-retention)]

What Anthropic stores when someone attests on the Security posture page: the fields and comment, how long they are kept, and how data-handling settings apply.

#### [buttons](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/oauth-apps/buttons.md) [[Source](https://platform.claude.com/docs/en/manage-claude/oauth-apps/buttons)]

HTML, CSS, colors, sizes and logo for the "Link your Claude organization" button used to start Linked billing.

#### [cyber-verification-program](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/enterprise-frontier-safeguards/cyber-verification-program.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/cyber-verification-program)]

Where the Cyber Verification Program works with Enterprise Frontier Safeguards (Claude Platform, Claude Platform on AWS, Google Cloud platforms), and what Legacy ZDR needs.

#### [feature-support](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/inference-provider/feature-support.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/inference-provider/feature-support)]

Which inference providers support web tools, inference regions, model fallback, and fast mode in self-hosted Managed Agents.

#### [git-repositories](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/git-repositories.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/git-repositories)]

Choosing which Git hosts self-hosted agents can clone from and which branches they can push to.

#### [mcp-servers](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/mcp-servers.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/mcp-servers)]

Choosing which MCP servers self-hosted agents can reach, including servers on a private network.

#### [restore-a-backup](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/restore-a-backup.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/restore-a-backup)]

Replacing a self-hosted deployment's database with a backup and starting the release the backup came from.

#### [roll-back](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/roll-back.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/roll-back)]

Returning a self-hosted deployment to the previous release after an upgrade, with or without restoring the database backup.

#### [special-cases](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/upgrade/special-cases.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/upgrade/special-cases)]

Extra upgrade work for particular Kubernetes, Docker Compose, database, sign-in and network setups.

#### [troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/troubleshooting)]

Fixes for failed upgrades and rollbacks, stalled sessions, and missing tools in self-hosted Managed Agents.

#### [web-tools](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/web-tools.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/web-tools)]

Turning on web search and web fetch for self-hosted agents and limiting which sites they can read.

### Changed documents

#### [access-transparency](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/access-transparency.md) [[Source](https://platform.claude.com/docs/en/manage-claude/access-transparency)]

* Organizations with Enterprise Frontier Safeguards or Enterprise Data Controls don't need to request Access Transparency. [[line 46](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/access-transparency.md?plain=1#L46)] [[Source](https://platform.claude.com/docs/en/manage-claude/access-transparency#getting-started)]
* Attaching a customer-managed key can turn on Access Transparency, with different scope per platform. [[lines 66-76](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/access-transparency.md?plain=1#L66-L76)] [[Source](https://platform.claude.com/docs/en/manage-claude/access-transparency#access-transparency-with-customer-managed-keys)]

#### [api-and-data-retention](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/api-and-data-retention.md) [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)]

* HIPAA readiness can't be turned on if Anthropic has a record that the organization doesn't process PHI. [[line 110](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L110)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#getting-started-with-hipaa-readiness)]
* Legacy ZDR organizations can use Covered Models by enabling 30-day retention per workspace; new default workspace retention section. [[lines 168-182](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L168-L182)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#enable-30-day-retention-for-a-workspace)]

#### [bash-tool](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/agents-and-tools/tool-use/bash-tool.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool)]

* Example sessions now unset `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN` and `ANTHROPIC_IDENTITY_TOKEN` so Claude's commands don't inherit them. [[lines 325-329](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/agents-and-tools/tool-use/bash-tool.md?plain=1#L325-L329)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool#implement-the-bash-tool)]

#### [differences](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/differences.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/differences)]

* Rewritten as a table of unsupported hosted features (cloud environments, Messages API, webhooks, outcomes, prebuilt skills, Files API), each with an alternative. [[lines 11-19](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/self-hosted/differences.md?plain=1#L11-L19)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/differences#differences)]

#### [opentelemetry](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/opentelemetry.md) [[Source](https://platform.claude.com/docs/en/manage-claude/opentelemetry)]

* Claude Models on Google Cloud (Anthropic managed) listed in beta; coverage table adds Message Batches, MCP connector tools and other SDK requests; list of OTLP partners. [[lines 36-97](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/opentelemetry.md?plain=1#L36-L97)] [[Source](https://platform.claude.com/docs/en/manage-claude/opentelemetry#opentelemetry)]

#### [opentelemetry/sdk](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/opentelemetry/sdk.md) [[Source](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk)]

* TypeScript setup now installs and configures context-async-hooks and W3C propagators. [[lines 72-190](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/manage-claude/opentelemetry/sdk.md?plain=1#L72-L190)] [[Source](https://platform.claude.com/docs/en/manage-claude/opentelemetry/sdk#1-install-the-sdk)]

#### [permission-policies](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/permission-policies.md) [[Source](https://platform.claude.com/docs/en/managed-agents/permission-policies)]

* Terraform examples now use object syntax for `permission_policy` (e.g. `{ always_ask = {} }`), matching the provider's breaking changes. [[line 238](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/managed-agents/permission-policies.md?plain=1#L238)] [[Source](https://platform.claude.com/docs/en/managed-agents/permission-policies#agent-toolset-permissions)]

#### [release-notes/overview](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/release-notes/overview.md) [[Source](https://platform.claude.com/docs/en/release-notes/overview)]

* December 15–16 entries: API tracing for the advisor tool, Managed Agents compactions, the OpenAI-compatible endpoint and MCP requests; tracing on Google Cloud (Anthropic managed); stricter rejection of Claude API calls from `limited` network sandboxes; breaking Terraform provider changes. [[lines 15-27](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/release-notes/overview.md?plain=1#L15-L27)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#december-16-2026)]

#### [spans](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/api/opentelemetry/spans.md) [[Source](https://platform.claude.com/docs/en/api/opentelemetry/spans)]

* Added span kind row, MCP client spans, unset status semantics, and `user.id` and `error.type` attributes. [[lines 51-95](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/api/opentelemetry/spans.md?plain=1#L51-L95)] [[Source](https://platform.claude.com/docs/en/api/opentelemetry/spans#span-names-and-kinds)]

#### [text-editor-tool](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/agents-and-tools/tool-use/text-editor-tool.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool)]

* `safe_replace` examples now handle invalid Unicode, preserve `$` patterns in replacement text, and check write errors. [[lines 1984-2097](https://github.com/gpambrozio/ClaudeDocs/blob/57851f726918b1c088b5ba434936c264c73c246d/docs-md/api/agents-and-tools/tool-use/text-editor-tool.md?plain=1#L1984-L2097)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool#follow-implementation-best-practices)]
