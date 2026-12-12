# [Claude docs changes for December 12th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/ae86e1315aaaba7e98a4d17b72155d45f78bcac8) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/ae86e1315aaaba7e98a4d17b72155d45f78bcac8)]

## Executive Summary
- Bash sandboxing docs were reorganized into an overview plus four new pages (setup, admin config, reference, troubleshooting), with new `sandbox.credentials.*` settings for hiding or masking credentials and a new `sandbox.allowNewRepositories` option
- Claude Code 2.1.346 adds OpenTelemetry improvements (system prompt logging, error status on spans), `cc_entrypoint` in gateway requests, and many fixes for `/rewind`, compaction, subagents and VS Code
- New `/eval-builder` command lets you test which past bugs `/code-review` catches and tune `REVIEW.md` and Claude Approvals classifiers
- Admins can now turn off personal cloud environments, and `claude --cloud` can bundle and upload a local repository without a GitHub remote
- API: new Claude Tag API docs, Managed Agents limited-sandbox Claude API restrictions (enforced fully from December 14, 2026), and many new Compliance API activity types

## New Claude Code versions

### [2.1.346](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/versions/2.1.346.md)

#### New features

* Added `sandbox.allowNewRepositories` for macOS so sandboxed commands can clone or create git repositories inside the project
* Added `OTEL_LOG_SYSTEM_PROMPTS` to put custom and appended system prompts on OpenTelemetry trace spans (off by default)
* Added `error.type`, request settings and tool names to OpenTelemetry spans; failed turns now have status error, so check dashboards and alerts
* Added `cc_entrypoint` to `metadata.user_id` in LLM gateway requests (`CLAUDE_CODE_ATTRIBUTION_HEADER=0` omits it)
* Added a warning in `claude plugin uninstall` and `/plugin` when a plugin's saved options or secrets may not have been deleted
* Self-hosted runner: added secret-expiry warnings and expiry metric, plus the `claude_code_self_hosted_runner_session_queue_wait_seconds` metric
* VS Code: support for MCP servers that ask you to open a link (such as a sign-in page) and for their forms

#### Existing feature improvements

* Auto mode now checks Claude's edits to scripts run by your `PreToolUse` and `PermissionRequest` hooks
* Background MCP tool results over 50,000 characters are saved to a file (tools can raise this with `anthropic/maxResultSizeChars`)
* `claude mcp get` now redacts secret header and environment values
* `claude -p` with text/JSON output exits with status 1 when a skill or custom command can't build its prompt
* The sandbox keeps Claude Code's own program read-only on macOS and Linux
* (Breaking, Linux) The sandbox starts the system's `bwrap` and `socat` regardless of `PATH` order; managed `sandbox.bwrapPath` and `sandbox.socatPath` override
* `claude plugin validate` reports files in a plugin's `bin/` folder as a note, so `--strict` no longer fails
* Cloud sessions: when network settings block a site, Claude can use an allowed official source or ask you to allow the site
* Faster PowerShell start on Bedrock, Vertex and Foundry (`CLAUDE_CODE_DISABLE_SHELL_HEAD_START=1` turns it off)
* npm 12 installs give a fix command when the install script is skipped, and exit with status 126
* VS Code: usage bars warn at the same percentages as claude.ai; chats open faster when git is slow

#### Major bug fixes

* Fixed Claude ignoring your next message after Esc on `/compact` or a `!` command, and "Summarize from here" in `/rewind` losing conversation
* Fixed "Prompt is too long" failures after large `CLAUDE.md` changes and truncated summaries
* Fixed deleting a background session in `claude agents` also deleting a worktree used by another session
* Fixed subagents ending early after starting a Monitor, and commands with `timeout` over 10 minutes stopping early in `claude -p`, the SDK and cloud sessions
* Fixed Claude not loading a folder's `AGENTS.md` after `/cd`, and `InstructionsLoaded` not firing for subfolder `AGENTS.md`
* Fixed an organization effort cap of `low` or `medium` not applying with `CLAUDE_CODE_EFFORT_LEVEL=auto`/`unset`
* Fixed Git over SSH failing in the sandbox with symlinked `~/.ssh`, and Linux sandboxed writes to hidden `~/.ssh`, `~/.aws`, `~/.okta` silently lost
* Fixed Grep missing matches in CRLF files, and built-in commands like `/login` running a same-named skill
* Fixed web search 400 on Vertex AI and Bedrock failures with `eager_input_streaming`
* VS Code: fixed edits lost or missing when typing at the same time, unsent text loss on extension restart, and Rewind code deleting files only the original session edited

-----

## Claude Code changes

### New Documents

#### [eval-builder](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/eval-builder.md) [[Source](https://code.claude.com/docs/en/eval-builder)]

Describes the `/eval-builder` command, which shows which of your repository's past bugs `/code-review` misses, helps write `REVIEW.md` rules to catch more of them, and tests Claude Approvals classifiers. Requires feature-flag fetching.

#### [sandbox-admin-config](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/sandbox-admin-config.md) [[Source](https://code.claude.com/docs/en/sandbox-admin-config)]

How to require Bash sandboxing for an organization through managed settings.

#### [sandbox-reference](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/sandbox-reference.md) [[Source](https://code.claude.com/docs/en/sandbox-reference)]

Reference for Bash sandboxing: the network proxy, credentials hidden by default, and sandbox behavior details.

#### [sandbox-setup](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/sandbox-setup.md) [[Source](https://code.claude.com/docs/en/sandbox-setup)]

How to choose a sandbox mode (including auto-allow), turn Bash sandboxing on, verify it, and change which folders, hosts and credentials sandboxed commands can reach, including the unsandboxed retry escape hatch.

#### [sandbox-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/sandbox-troubleshooting.md) [[Source](https://code.claude.com/docs/en/sandbox-troubleshooting)]

Troubleshooting for Bash sandboxing: `Sandbox is required` errors, Ubuntu AppArmor restrictions on bubblewrap, `bwrap` uid map errors, Chromium/root user namespaces, and settings that can't be changed.

### Changed documents

#### [sandboxing](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/sandboxing.md) [[Source](https://code.claude.com/docs/en/sandboxing)]

* The page was rewritten (about 1,200 lines changed) as a "Bash sandboxing overview": what it is, which commands it limits, how it works with permissions; setup, admin, reference and troubleshooting content moved to the new sandbox-* pages. [[lines 1-30](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/sandboxing.md?plain=1#L1-L30)] [[Source](https://code.claude.com/docs/en/sandboxing#bash-sandboxing-overview)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* New settings: `precomputeCompactionEnabled`, `sandbox.allowNestedUserNamespaces`, `sandbox.allowNewRepositories`, and `sandbox.credentials` with `allowPlaintextInject`, `awsPairs`, `envVars`, `files` and `preset`; sandbox entries now link to the new pages. [[lines 179-206](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/settings-reference.md?plain=1#L179-L206)] [[Source](https://code.claude.com/docs/en/settings-reference#settings-index)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* New variables: `CCR_FORCE_BUNDLE`, `CLAUDE_CODE_DEBUG_LOGS_DIR`, `CLAUDE_CODE_DISABLE_SHELL_HEAD_START`, `CLAUDE_CODE_OTEL_DIAG_STDERR`, `CLAUDE_CODE_SKIP_PROMPT_HISTORY`, `CLAUDE_CODE_USE_POWERSHELL_TOOL` on Linux/macOS/WSL, `MCP_CONNECTION_NONBLOCKING`, `MCP_CONNECT_TIMEOUT_MS`. [[lines 199-521](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/env-vars.md?plain=1#L199-L521)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* `MAX_MCP_OUTPUT_TOKENS` now notes tools declaring `anthropic/maxResultSizeChars` use their own limit. [[line 517](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/env-vars.md?plain=1#L517)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* Subprocess env scrub: `HTTP_PROXY` credentials left in place; on Linux/WSL2 scrub also turns off sandbox hidden credentials; advice to narrow GitHub Actions `permissions`. [[lines 594-606](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/env-vars.md?plain=1#L594-L606)] [[Source](https://code.claude.com/docs/en/env-vars#what-the-subprocess-environment-scrub-removes)]
* Feature-flag fetching now also affects `claude --cloud` repository upload and `/eval-builder`. [[lines 617-629](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/env-vars.md?plain=1#L617-L629)] [[Source](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* `if` filter is best-effort: when Bash input can't be split, the hook runs without applying the pattern. [[line 473](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L473)] [[Source](https://code.claude.com/docs/en/hooks#how-if-patterns-match-bash-commands)]
* Clarified exec form (`args`) vs shell form for command hooks. [[line 492](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L492)] [[Source](https://code.claude.com/docs/en/hooks#exec-form-and-shell-form)]
* `${CLAUDE_PROJECT_DIR}` stays at the session start directory in worktrees. [[lines 642-650](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L642-L650)] [[Source](https://code.claude.com/docs/en/hooks#reference-scripts-by-path)]
* Command hooks on macOS/Linux have no controlling terminal and can't open `/dev/tty`. [[line 775](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L775)] [[Source](https://code.claude.com/docs/en/hooks#hook-input-and-output)]
* `PreModelSwitch`/`PostModelSwitch` hooks receive `from_model` and `to_model`; `SessionStart` may get `model`. [[line 801](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L801)] [[Source](https://code.claude.com/docs/en/hooks#common-input-fields)]
* Oversized hook output is saved to a file in the session directory with a path and preview. [[line 1141](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L1141)] [[Source](https://code.claude.com/docs/en/hooks#json-output)]
* `initialUserMessage` also works in `-p`, SDK, VS Code and cloud sessions. [[line 1391](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L1391)] [[Source](https://code.claude.com/docs/en/hooks#sessionstart-decision-control)]
* `InstructionsLoaded` fires for directly read `AGENTS.md` on v2.1.346+. [[line 1524](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L1524)] [[Source](https://code.claude.com/docs/en/hooks#instructionsloaded)]
* `ExitPlanMode` `allowedPrompts` is deprecated and ignored. [[line 2116](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/hooks.md?plain=1#L2116)] [[Source](https://code.claude.com/docs/en/hooks#exitplanmode)]

#### [permissions](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/permissions.md) [[Source](https://code.claude.com/docs/en/permissions)]

* Documented the built-in set of read-only Bash commands that run without prompts in working directories, and when they still prompt. [[lines 298-310](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/permissions.md?plain=1#L298-L310)] [[Source](https://code.claude.com/docs/en/permissions#read-only-commands)]
* Clarified bare `WebFetch` rule vs `WebFetch(domain:*)`. [[line 588](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/permissions.md?plain=1#L588)] [[Source](https://code.claude.com/docs/en/permissions#allow-or-deny-every-fetch)]
* New section "Hook approvals in auto mode": `allow` from `PreToolUse`/`PermissionRequest` hooks in skills, commands or subagents is ignored; move the hook to a settings file to lift this. [[lines 713-722](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/permissions.md?plain=1#L713-L722)] [[Source](https://code.claude.com/docs/en/permissions#hook-approvals-in-auto-mode)]
* Moving directories also disconnects the previous directory's project/local MCP servers. [[line 761](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/permissions.md?plain=1#L761)] [[Source](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* Reconnect behavior: `/mcp` shows pending/retrying servers, which can retry for up to about a day. [[line 400](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/mcp.md?plain=1#L400)] [[Source](https://code.claude.com/docs/en/mcp#mid-session-drops-of-a-remote-server)]
* MCP tasks now work in the VS Code extension (forms on v2.1.346+) and local desktop sessions; expanded lists of where tasks are available. [[lines 566-609](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/mcp.md?plain=1#L566-L609)] [[Source](https://code.claude.com/docs/en/mcp#mcp-tasks-in-vs-code-and-the-desktop-app)]
* MCP skills work in VS Code, Desktop and terminal, and are off with CMEK or product feedback turned off for API-key/Console logins. [[lines 1958-2030](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/mcp.md?plain=1#L1958-L2030)] [[Source](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers)]

#### [memory](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/memory.md) [[Source](https://code.claude.com/docs/en/memory)]

* Added `/context all` check for loaded memory files, a note on `CLAUDE.local.md`, symlinked rules outside the working directory treated as external imports, and the `/config` **Project instructions** setting. [[lines 82-404](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/memory.md?plain=1#L82-L404)] [[Source](https://code.claude.com/docs/en/memory#set-up-a-project-claudemd)]
* Warning at startup and in `/status` when memory files are too large. [[line 640](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/memory.md?plain=1#L640)] [[Source](https://code.claude.com/docs/en/memory#my-claudemd-is-too-large)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* New sandbox error entries (`Sandbox is required…`, AppArmor/bwrap errors, settings overridden) pointing to the sandbox troubleshooting page. [[lines 396-493](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/errors.md?plain=1#L396-L493)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* New Microsoft Foundry authentication-failed error, self-hosted environment errors, and voice dictation disabled error. [[lines 581-590](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/errors.md?plain=1#L581-L590)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* Expanded worktree isolation refusal reasons. [[lines 5687-5700](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/errors.md?plain=1#L5687-L5700)] [[Source](https://code.claude.com/docs/en/errors#write-or-command-blocked-because-the-path-names-a-network-location)]

#### [cloud-environments](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/cloud-environments.md) [[Source](https://code.claude.com/docs/en/cloud-environments)]

* New "Turn off personal environments" section: admins can restrict members to shared environments and set a default environment. [[lines 201-224](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/cloud-environments.md?plain=1#L201-L224)] [[Source](https://code.claude.com/docs/en/cloud-environments#turn-off-personal-environments)]
* Onboarding sets up a **Default** environment. [[line 42](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/cloud-environments.md?plain=1#L42)] [[Source](https://code.claude.com/docs/en/cloud-environments#the-default-environment)]

#### [claude-code-on-the-web](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/claude-code-on-the-web.md) [[Source](https://code.claude.com/docs/en/claude-code-on-the-web)]

* `claude --cloud` can bundle and upload a local repository (git 2.31+ required on macOS/Linux/WSL, size limits apply). [[lines 144-167](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L144-L167)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#send-local-repositories-without-github)]
* Permission mode selection for cloud sessions outside Projects. [[line 254](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L254)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#permission-modes-in-cloud-sessions)]

#### [desktop-ios-simulator](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/desktop-ios-simulator.md) [[Source](https://code.claude.com/docs/en/desktop-ios-simulator)]

* New section "Test a tvOS or visionOS app" for Apple TV and Apple Vision Pro simulators. [[lines 186-224](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/desktop-ios-simulator.md?plain=1#L186-L224)] [[Source](https://code.claude.com/docs/en/desktop-ios-simulator#test-a-tvos-or-visionos-app)]
* Simulator pane supports tap/swipe, hardware button shortcuts and rotation. [[line 94](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/desktop-ios-simulator.md?plain=1#L94)] [[Source](https://code.claude.com/docs/en/desktop-ios-simulator#control-the-simulator-yourself)]

#### [worktrees](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/worktrees.md) [[Source](https://code.claude.com/docs/en/worktrees)]

* Isolation checks block Bash/Monitor commands that redirect git to the main checkout; documented what they miss. [[lines 132-140](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/worktrees.md?plain=1#L132-L140)] [[Source](https://code.claude.com/docs/en/worktrees#how-claude-code-enforces-isolation)]
* Shared `.git` directory note for sandboxed worktrees. [[line 280](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/worktrees.md?plain=1#L280)] [[Source](https://code.claude.com/docs/en/worktrees#what-worktrees-share-with-the-main-checkout)]

#### [remote-control](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/remote-control.md) [[Source](https://code.claude.com/docs/en/remote-control)]

* Added `/rc` footer indicator and status panel with URL and QR code; crashed server-mode sessions are served again on message; long-lived tokens can't establish Remote Control. [[lines 155-454](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/remote-control.md?plain=1#L155-L454)] [[Source](https://code.claude.com/docs/en/remote-control#check-connection-status)]

#### [monitoring-usage](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/monitoring-usage.md) [[Source](https://code.claude.com/docs/en/monitoring-usage)]

* Custom resource attributes are also attached to every datapoint; new `client.platform` attribute; new `sandbox_override` and `sandbox_network` permission decision sources. [[lines 476-1198](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/monitoring-usage.md?plain=1#L476-L1198)] [[Source](https://code.claude.com/docs/en/monitoring-usage#multi-team-organization-support)]

#### [artifacts](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/artifacts.md) [[Source](https://code.claude.com/docs/en/artifacts)]

* Automatic title and tab icon, `/artifacts` reads list from claude.ai, and new "Offer a file download" guidance (viewer blocks self-started downloads). [[lines 65-274](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/artifacts.md?plain=1#L65-L274)] [[Source](https://code.claude.com/docs/en/artifacts#create-an-artifact)]

#### [skills](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/skills.md) [[Source](https://code.claude.com/docs/en/skills)]

* New "Turn off skill sync" section; reserved `anthropic-skills` name. [[lines 293-320](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/skills.md?plain=1#L293-L320)] [[Source](https://code.claude.com/docs/en/skills#turn-off-skill-sync)]

#### [llm-gateway](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/llm-gateway.md) [[Source](https://code.claude.com/docs/en/llm-gateway)]

* New section on keeping dynamic workflows off in gateway sessions via `disableWorkflows` or `allowedProviders`. [[line 66](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/llm-gateway.md?plain=1#L66)] [[Source](https://code.claude.com/docs/en/llm-gateway#keep-dynamic-workflows-off-in-gateway-sessions)]

#### [sub-agents](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/sub-agents.md) [[Source](https://code.claude.com/docs/en/sub-agents)]

* Worktree isolation checks differ by tool (Bash/Monitor vs PowerShell). [[line 282](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/claude-code/sub-agents.md?plain=1#L282)] [[Source](https://code.claude.com/docs/en/sub-agents#write-subagent-files)]

-----

## API changes

### New Documents

#### [claude-tag-api](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/claude-tag-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api)]

Documents the Claude Tag API (beta, Claude Enterprise only): 14 endpoints across four resources for reading and changing Claude Tag settings on Slack channels and workspaces and attaching Access bundles. Needs `read:claude_tag`/`write:claude_tag` scopes and the `experimental-claude-tag-2026-10-21` beta header.

#### [limited-sandbox-api-calls](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/managed-agents/limited-sandbox-api-calls.md) [[Source](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls)]

Explains that the Claude API rejects some calls from cloud sandboxes with `limited` networking (such as using another organization's key, or creating agents/sessions from sandbox code). Many are accepted until December 14, 2026.

#### [migration](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/managed-agents/limited-sandbox-api-calls/migration.md) [[Source](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/migration)]

How to move rejected calls out of the sandbox.

#### [rejected-calls](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/managed-agents/limited-sandbox-api-calls/rejected-calls.md) [[Source](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/rejected-calls)]

Which calls are rejected and how the errors look.

#### [troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/managed-agents/limited-sandbox-api-calls/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls/troubleshooting)]

Troubleshooting steps for sandbox Claude API call failures.

#### SDK reference pages (api/csharp, go, java, php, python, ruby, typescript)

Seven new top-level per-language API reference pages (about 1,270 lines each) were added under `docs-md/api/api/`.

### Changed documents

#### [compliance](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/compliance.md) [[Source](https://platform.claude.com/docs/en/api/compliance)]

* Compliance API activity types grew (671 to 683), adding e.g. `admin_request_resolved`, `ccr_cross_session_message_accepted`, `claude_artifact_listing_lock_updated`, `claude_artifact_organization_pin_updated`, `claude_desktop_deployment_configuration_updated`. [[lines 1-200](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/compliance.md?plain=1#L1-L200)] [[Source](https://platform.claude.com/docs/en/api/compliance#compliance-api)]

#### [activities](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/compliance/activities.md) [[Source](https://platform.claude.com/docs/en/api/compliance/activities)]

* Activities endpoint documents that multi-organization sign-in and security-setting activities are copied per organization, and pages may hold fewer than `limit` items while `has_more` is true. [[lines 14-30](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/compliance/activities.md?plain=1#L14-L30)] [[Source](https://platform.claude.com/docs/en/api/compliance/activities#query-compliance-activities)]

#### [spend_limits](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/beta/organization/spend_limits.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/spend_limits)]

* Added read-only `auto_raise` object on spend limits (`expires_at`, `reverts_to`) for automatically approved per-user limit increases. [[line 258](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/beta/organization/spend_limits.md?plain=1#L258)] [[Source](https://platform.claude.com/docs/en/api/beta/organization/spend_limits#returns)]

#### [analytics](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/beta/organization/analytics.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/analytics)]

* Distinct-count descriptions no longer name HLL; wording now "approximate (typical error <2%)". [[line 206](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/beta/organization/analytics.md?plain=1#L206)] [[Source](https://platform.claude.com/docs/en/api/beta/organization/analytics#beta-analytics-chat-cowork-unified-chat-metrics)]

#### [compliance-content-data](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/compliance-content-data.md) [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-content-data)]

* Added deletion of projects and files in the new projects experience (also deletes remote sessions). [[lines 1-78](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/compliance-content-data.md?plain=1#L1-L78)] [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-content-data#warning-this-operation-permanently-deletes-the-chat-all-of-its-messages)]

#### [compliance-errors](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/compliance-errors.md) [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-errors)]

* Expanded compliance error documentation. [[lines 1-113](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/compliance-errors.md?plain=1#L1-L113)] [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-errors#compliance-errors)]

#### [cmek-coverage-claude-enterprise](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/cmek-coverage-claude-enterprise.md) [[Source](https://platform.claude.com/docs/en/manage-claude/cmek-coverage-claude-enterprise)]

* New "Search and your key" section: search indexes from before key setup stay under Anthropic's key, and some search terms appear in request URLs. [[lines 1-18](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/cmek-coverage-claude-enterprise.md?plain=1#L1-L18)] [[Source](https://platform.claude.com/docs/en/manage-claude/cmek-coverage-claude-enterprise#cmek-coverage-claude-enterprise)]

#### [inference-hooks-endpoint](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/inference-hooks-endpoint.md) [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint)]

* Signature verification samples now reject an empty key in every language. [[lines 1-17](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/inference-hooks-endpoint.md?plain=1#L1-L17)] [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint#run-with-python-serverpy)]

#### [environments](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/managed-agents/environments.md) [[Source](https://platform.claude.com/docs/en/managed-agents/environments)]

* New "Claude API calls from a limited sandbox" subsection and a warning not to give agents Claude API keys, even in a vault. [[lines 1-6](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/managed-agents/environments.md?plain=1#L1-L6)] [[Source](https://platform.claude.com/docs/en/managed-agents/environments#yaml-language-server-schemahttpsplatformclaudecomschemasantbetaenvironmentjson)]

#### [overview](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/release-notes/overview.md) [[Source](https://platform.claude.com/docs/en/release-notes/overview)]

* Added December 11, 2026 release note about Compliance API project deletion. [[lines 1-4](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/release-notes/overview.md?plain=1#L1-L4)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#overview)]

#### [webhooks](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/beta/webhooks.md) [[Source](https://platform.claude.com/docs/en/api/beta/webhooks)]

* Webhooks reference expanded across all SDK languages (largest additions in Ruby, Python, Java and Go). [[lines 1-100](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/api/beta/webhooks.md?plain=1#L1-L100)] [[Source](https://platform.claude.com/docs/en/api/beta/webhooks#webhooks)]

#### [go](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/cli-sdks-libraries/sdks/go.md) [[Source](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/go)]

* Go SDK page substantially revised (about 190 lines changed); Java SDK page also revised. [[lines 1-100](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/cli-sdks-libraries/sdks/go.md?plain=1#L1-L100)] [[Source](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/go#go)]

#### [api](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/opentelemetry/api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api)]

* OpenTelemetry API page updated. [[lines 1-30](https://github.com/gpambrozio/ClaudeDocs/blob/ae86e1315aaaba7e98a4d17b72155d45f78bcac8/docs-md/api/manage-claude/opentelemetry/api.md?plain=1#L1-L30)] [[Source](https://platform.claude.com/docs/en/manage-claude/opentelemetry/api#sign-in-once-as-an-admin-which-opens-a-browser)]

