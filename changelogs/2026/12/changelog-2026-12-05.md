# [Claude docs changes for December 5th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/41a19fb9dd406be98337d2c3946498d710135781) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/41a19fb9dd406be98337d2c3946498d710135781)]

## Executive Summary
- New `allowedAdminConsoleOrgUUIDs` managed setting restricts which Enterprise Admin Console organizations a machine accepts settings from, with matching `/status` diagnostics (`Skipped sources`, `Partly applied sources`)
- The `browserExternalPageTools` and `disableBrowserExternalNavigation` settings now also restrict the built-in browser in Desktop's Cowork and chat, and computer use becomes available in public beta for Team and Enterprise plans
- Security hardening guidance: the channels webhook example now rejects non-local `Host` and any `Origin` headers, and `claude -p` without `--bare` is documented as running project hooks and MCP servers even in untrusted folders
- `ConfigChange` hooks can now block the settings or skill reload that follows a change, and skills document how `allowed-tools` grants work
- The Usage & Cost Analytics API can report across a parent organization's child organizations using a new parent-level `read:analytics` key

## New Claude Code versions

No new version files in this update.

-----

## Claude Code changes

### New Documents

None.

### Changed documents

#### [agent-sdk/agent-loop](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/agent-loop.md) [[Source](https://code.claude.com/docs/en/agent-sdk/agent-loop)]

* `bypassPermissions` mode note: run the agent as a non-root user on Linux and macOS to avoid a startup failure. [[line 234](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/agent-loop.md?plain=1#L234)] [[Source](https://code.claude.com/docs/en/agent-sdk/agent-loop#permission-mode)]
* Clarified that turn and budget limits end the run at the turn that reaches them, and that CLAUDE.md is prompt-cached. [[line 193](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/agent-loop.md?plain=1#L193)] [[Source](https://code.claude.com/docs/en/agent-sdk/agent-loop#turns-and-budget)]

#### [agent-sdk/configuration](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/configuration.md) [[Source](https://code.claude.com/docs/en/agent-sdk/configuration)]

* Documented `maxTurns` / `maxBudgetUsd` caps (off by default) and the `error_max_turns` / `error_max_budget_usd` result subtypes. [[line 139](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/configuration.md?plain=1#L139)] [[Source](https://code.claude.com/docs/en/agent-sdk/configuration#limit-turns-and-spend)]

#### [agent-sdk/python](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/python.md) [[Source](https://code.claude.com/docs/en/agent-sdk/python)]

* `TaskNotificationMessage` data now carries `duration_ms` for shell commands (Claude Code v2.1.334+). [[line 1915](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/python.md?plain=1#L1915)] [[Source](https://code.claude.com/docs/en/agent-sdk/python#tasknotificationmessage)]

#### [agent-sdk/quickstart](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/quickstart.md) [[Source](https://code.claude.com/docs/en/agent-sdk/quickstart)]

* Examples now pre-approve `Read` and `Glob` via `allowedTools` alongside `acceptEdits`. [[line 157](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/quickstart.md?plain=1#L157)] [[Source](https://code.claude.com/docs/en/agent-sdk/quickstart#build-an-agent-that-finds-and-fixes-bugs)]

#### [agent-sdk/skills](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/skills.md) [[Source](https://code.claude.com/docs/en/agent-sdk/skills)]

* Prompts starting with `/<name>` run user-invocable skills regardless of the `skills` option. [[line 156](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/skills.md?plain=1#L156)] [[Source](https://code.claude.com/docs/en/agent-sdk/skills#dispatch-commands-by-name)]

#### [agent-sdk/subagents](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/subagents.md) [[Source](https://code.claude.com/docs/en/agent-sdk/subagents)]

* Spend cap (`maxBudgetUsd`) now documented as a subagent limit: refuses new subagents with `Budget limit reached` and stops running background ones. [[line 624](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/subagents.md?plain=1#L624)] [[Source](https://code.claude.com/docs/en/agent-sdk/subagents#cap-subagent-depth-concurrency-and-spend)]

#### [agent-sdk/typescript](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/typescript.md) [[Source](https://code.claude.com/docs/en/agent-sdk/typescript)]

* `allowDangerouslySkipPermissions` is required to switch into `bypassPermissions` via `setPermissionMode()`. [[line 545](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L545)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#options)]
* New method to change settings on a running session without restarting the query. [[line 770](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L770)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#applyflagsettings)]
* MCP `structuredContent` over 1,048,576 characters is omitted and flagged with `structuredContentOmitted: true`. [[line 1833](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L1833)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#sdkusermessage)]
* New result diagnostics `request_sent_wall_ms` and `first_content_frame_ms`. [[lines 1951-1952](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L1951-L1952)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#sdkresultmessage)]
* New `auto_mode_unchecked` field on `SDKPermissionDenial` (`no_check_in_session` / `no_verdict`); a `success` result may carry `is_error: true` unless `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` is set. [[lines 2348-2358](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L2348-L2358)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#sdkpermissiondenial)]
* `McpServerProvenance.built_in` marks servers belonging to Desktop or the VS Code extension. [[line 5316](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L5316)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#mcpserverprovenance)]
* `SDKTaskNotificationMessage` gained `reason` (`worker_restart`, `unfinished_at_resume`), `task_type`, and `duration_ms`. [[lines 5687-5710](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L5687-L5710)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#sdktasknotificationmessage)]

#### [agent-sdk/user-input](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/user-input.md) [[Source](https://code.claude.com/docs/en/agent-sdk/user-input)]

* `canUseTool` examples now show denying with "User declined" when the user rejects the prompt. [[line 249](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-sdk/user-input.md?plain=1#L249)] [[Source](https://code.claude.com/docs/en/agent-sdk/user-input#respond-to-tool-requests)]

#### [agent-view](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-view.md) [[Source](https://code.claude.com/docs/en/agent-view)]

* Dispatched sessions take the permission mode from the target directory's settings; example added. [[line 700](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-view.md?plain=1#L700)] [[Source](https://code.claude.com/docs/en/agent-view#permission-mode)]
* macOS 15+ `no route to host` fix: grant Local Network permission to background sessions. [[line 1000](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-view.md?plain=1#L1000)] [[Source](https://code.claude.com/docs/en/agent-view#background-sessions-cant-reach-local-network-hosts-on-macos)]
* Version history: v2.1.337 opens agent view with a single `←` press; v2.1.198 notes on notifications, worktree draft PRs, and `/login`. [[lines 1038-1114](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/agent-view.md?plain=1#L1038-L1114)] [[Source](https://code.claude.com/docs/en/agent-view#version-history)]

#### [approvals-github-rules](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/approvals-github-rules.md) [[Source](https://code.claude.com/docs/en/approvals-github-rules)]

* PRs still holding the neutral observe-mode check can merge unevaluated; rerun the check before merging or queueing. [[lines 24-79](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/approvals-github-rules.md?plain=1#L24)] [[Source](https://code.claude.com/docs/en/approvals-github-rules#merges-without-human-review)]

#### [approvals-policy](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/approvals-policy.md) [[Source](https://code.claude.com/docs/en/approvals-policy)]

* Clarified how the deciding policy file is chosen: the nearest enforcing one containing an applicable `verdict` rule. [[lines 67-308](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/approvals-policy.md?plain=1#L67)] [[Source](https://code.claude.com/docs/en/approvals-policy#policy-files-in-subdirectories)]

#### [approvals-pull-requests](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/approvals-pull-requests.md) [[Source](https://code.claude.com/docs/en/approvals-pull-requests)]

* New "Observe mode ended: not evaluated yet" check title and what to do. [[line 69](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/approvals-pull-requests.md?plain=1#L69)] [[Source](https://code.claude.com/docs/en/approvals-pull-requests#approvals-passed-or-nothing-ran)]

#### [auto-mode-config](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/auto-mode-config.md) [[Source](https://code.claude.com/docs/en/auto-mode-config)]

* `hard_deny` rules take precedence over user intent and `allow` exceptions. [[line 225](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/auto-mode-config.md?plain=1#L225)] [[Source](https://code.claude.com/docs/en/auto-mode-config#override-the-block-and-allow-rules)]

#### [channels-reference](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/channels-reference.md) [[Source](https://code.claude.com/docs/en/channels-reference)]

* Webhook example now rejects requests whose `Host` isn't local or that carry an `Origin` header, and non-POST requests, protecting against web pages and DNS rebinding; troubleshooting and a warning added. [[lines 93-100](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/channels-reference.md?plain=1#L93-L100)] [[line 450](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/channels-reference.md?plain=1#L450)] [[Source](https://code.claude.com/docs/en/channels-reference#example-build-a-webhook-receiver)]

#### [claude-apps-gateway-config](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/claude-apps-gateway-config.md) [[Source](https://code.claude.com/docs/en/claude-apps-gateway-config)]

* `session.jwt_secret` accepts an array for rotation (index 0 signs, all verify). [[line 198](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/claude-apps-gateway-config.md?plain=1#L198)] [[Source](https://code.claude.com/docs/en/claude-apps-gateway-config#session)]

#### [claude-apps-gateway-deploy](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/claude-apps-gateway-deploy.md) [[Source](https://code.claude.com/docs/en/claude-apps-gateway-deploy)]

* JWT secret rotation steps rewritten around the array form. [[lines 265-267](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/claude-apps-gateway-deploy.md?plain=1#L265-L267)] [[Source](https://code.claude.com/docs/en/claude-apps-gateway-deploy#jwt-secret-rotation)]

#### [computer-use](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/computer-use.md) [[Source](https://code.claude.com/docs/en/computer-use)]

* Available on Team and Enterprise in public beta (v2.1.336+, Owner must enable); Dispatch-spawned sessions can use it. [[lines 7-185](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/computer-use.md?plain=1#L7)] [[Source](https://code.claude.com/docs/en/computer-use#let-claude-use-your-computer-from-the-cli)]

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* New section: external browsing settings also apply to Cowork and chat. [[line 207](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop.md?plain=1#L207)] [[Source](https://code.claude.com/docs/en/desktop#external-browsing-settings-also-apply-to-cowork-and-chat)]
* Computer use: Team/Enterprise public beta (Desktop v18.33141.0+), background use on macOS 15+, updated enablement steps. [[lines 395-447](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop.md?plain=1#L395-L447)] [[Source](https://code.claude.com/docs/en/desktop#let-claude-use-your-computer)]
* Dispatch-spawned sessions can use computer use; app approvals expire after 30 minutes. [[line 662](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop.md?plain=1#L662)] [[Source](https://code.claude.com/docs/en/desktop#follow-a-session-that-dispatch-started)]
* Managed settings table updated for `browserExternalPageTools` and `disableBrowserExternalNavigation`. [[line 2317](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop.md?plain=1#L2317)] [[Source](https://code.claude.com/docs/en/desktop#managed-settings)]

#### [desktop-ios-simulator](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop-ios-simulator.md) [[Source](https://code.claude.com/docs/en/desktop-ios-simulator)]

* After allowing a device, actions run without prompts, but app launches follow your permission mode. [[line 119](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop-ios-simulator.md?plain=1#L119)] [[Source](https://code.claude.com/docs/en/desktop-ios-simulator#allow-a-device-the-first-time)]

#### [desktop-wsl](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop-wsl.md) [[Source](https://code.claude.com/docs/en/desktop-wsl)]

* Connectors work in WSL sessions with a third-party provider from Desktop v7.37095.0. [[line 47](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/desktop-wsl.md?plain=1#L47)] [[Source](https://code.claude.com/docs/en/desktop-wsl#if-the-terminal-or-connectors-are-unavailable)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* New `CLAUDE_CODE_DISABLE_STREAM_DAMAGE_CHECK`, `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR`, and `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS`; `CLAUDE_CODE_DISABLE_AUTO_MEMORY=0` forces auto memory on. [[lines 238-377](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/env-vars.md?plain=1#L238)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* New entries: auto mode can't determine safety, self-hosted runner network blocking, `Could not compact`, oversized VS Code messages, computer use policy errors, cloud sessions unavailable with non-essential traffic disabled, "Not logged in" guidance, and picked-folder session start failures. [[lines 35-529](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/errors.md?plain=1#L35)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* New `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` retry variable. [[line 682](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/errors.md?plain=1#L682)] [[Source](https://code.claude.com/docs/en/errors#tune-retry-behavior)]

#### [features-overview](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/features-overview.md) [[Source](https://code.claude.com/docs/en/features-overview)]

* Clarified that CLAUDE.md content loads at session start from managed, user, and project levels. [[line 221](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/features-overview.md?plain=1#L221)] [[Source](https://code.claude.com/docs/en/features-overview#context-cost-by-feature)]

#### [github-enterprise-server](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/github-enterprise-server.md) [[Source](https://code.claude.com/docs/en/github-enterprise-server)]

* GitHub App now needs Merge queues read permission and the `merge_group` event; new "Update an existing app" section. [[lines 67-73](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/github-enterprise-server.md?plain=1#L67-L73)] [[Source](https://code.claude.com/docs/en/github-enterprise-server#github-app-permissions)]

#### [headless](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/headless.md) [[Source](https://code.claude.com/docs/en/headless)]

* Warning: without `--bare`, `claude -p` runs project hooks and connects `.mcp.json` servers even in untrusted folders. [[line 37](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/headless.md?plain=1#L37)] [[Source](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode)]
* Background work can stop early when stdout is closed or the `--max-budget-usd` cap is reached. [[line 88](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/headless.md?plain=1#L88)] [[Source](https://code.claude.com/docs/en/headless#background-tasks-at-exit)]
* User-invoked skills and custom commands work with `-p`. [[line 382](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/headless.md?plain=1#L382)] [[Source](https://code.claude.com/docs/en/headless#create-a-commit)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* Command hooks accept a `shell` field (`bash` or `powershell`). [[line 455](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/hooks.md?plain=1#L455)] [[Source](https://code.claude.com/docs/en/hooks#command-hook-fields)]
* `ConfigChange` can block the settings/skills reload (`decision: "block"` or exit 2), except `policy_settings`. [[lines 1048-3180](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/hooks.md?plain=1#L3117)] [[Source](https://code.claude.com/docs/en/hooks#exit-code-2-behavior-per-event)]
* Advice for scripting `claude -p` over untrusted repositories. [[line 4391](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/hooks.md?plain=1#L4391)] [[Source](https://code.claude.com/docs/en/hooks#workspace-trust)]

#### [hooks-guide](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/hooks-guide.md) [[Source](https://code.claude.com/docs/en/hooks-guide)]

* `ConfigChange` matcher values listed; `PreToolUse` conflicts resolve most-restrictive-first (`deny`, `defer`, `ask`, `allow`). [[lines 359-516](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/hooks-guide.md?plain=1#L359)] [[Source](https://code.claude.com/docs/en/hooks-guide#audit-configuration-changes)]

#### [managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/managed-settings.md) [[Source](https://code.claude.com/docs/en/managed-settings)]

* `allowedAdminConsoleOrgUUIDs` listed as a sign-in key (ignored in remote settings). [[lines 50-205](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/managed-settings.md?plain=1#L50)] [[Source](https://code.claude.com/docs/en/managed-settings#choose-a-delivery-mechanism)]
* `/status` now shows `Skipped sources` (v2.1.242+) and `Partly applied sources`. [[line 320](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/managed-settings.md?plain=1#L320)] [[Source](https://code.claude.com/docs/en/managed-settings#read-the-source-in-status)]

#### [network-config](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/network-config.md) [[Source](https://code.claude.com/docs/en/network-config)]

* `api.github.com` added to required URLs (PR review status, auto mode repository visibility check). [[line 244](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/network-config.md?plain=1#L244)] [[Source](https://code.claude.com/docs/en/network-config#network-access-requirements)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* `"auto"` / `"bypassPermissions"` in project settings files don't take effect as `defaultMode`. [[line 67](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/permission-modes.md?plain=1#L67)] [[Source](https://code.claude.com/docs/en/permission-modes#which-mode-a-session-starts-in)]
* An approval covers one destructive action; add routine patterns to rules instead. [[line 551](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/permission-modes.md?plain=1#L551)] [[Source](https://code.claude.com/docs/en/permission-modes#approvals-you-state-in-conversation)]

#### [plugins/mods/api](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/plugins/mods/api.md) [[Source](https://code.claude.com/docs/en/plugins/mods/api)]

* New `$.ui.log(text)` and `$.process.open` documented. [[lines 219-419](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/plugins/mods/api.md?plain=1#L219)] [[Source](https://code.claude.com/docs/en/plugins/mods/api#show-something-without-starting-a-turn)]

#### [plugins/mods/create](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/plugins/mods/create.md) [[Source](https://code.claude.com/docs/en/plugins/mods/create)]

* `claude plugin validate` rejects names resembling Anthropic's own, such as a `claude-` prefix. [[line 363](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/plugins/mods/create.md?plain=1#L363)] [[Source](https://code.claude.com/docs/en/plugins/mods/create#share-your-mod)]

#### [plugins/loading](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/plugins/loading.md) [[Source](https://code.claude.com/docs/en/plugins/loading)]

* Plugins synced from claude.ai load last in name-collision order. [[line 430](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/plugins/loading.md?plain=1#L430)] [[Source](https://code.claude.com/docs/en/plugins/loading#name-conflicts)]

#### [self-hosted-environments-reference](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/self-hosted-environments-reference.md) [[Source](https://code.claude.com/docs/en/self-hosted-environments-reference)]

* New `--startup-timeout-min` flag, `CLAUDE_CODE_DISABLE_BOOT_IDLE_REPORT`, and `ready_idle_sessions` metric (v2.1.337+). Related `CLAUDE_RUNNER_REPORT_READY_IDLE` added to the configuration page. [[line 54](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/self-hosted-environments-reference.md?plain=1#L54)] [[Source](https://code.claude.com/docs/en/self-hosted-environments-reference#runner-cli-flags)]

#### [server-managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/server-managed-settings.md) [[Source](https://code.claude.com/docs/en/server-managed-settings)]

* Notes on `allowedAdminConsoleOrgUUIDs`, sessions starting before the settings fetch completes, and Desktop browser restrictions reaching Cowork. [[lines 225-440](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/server-managed-settings.md?plain=1#L225)] [[Source](https://code.claude.com/docs/en/server-managed-settings#per-key-exceptions-across-managed-sources)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* New `allowedAdminConsoleOrgUUIDs` entry (Managed scope; string or array). [[line 5218](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/settings-reference.md?plain=1#L5218)] [[Source](https://code.claude.com/docs/en/settings-reference#allowedadminconsoleorguuids)]
* `browserExternalPageTools` and `disableBrowserExternalNavigation` now describe Cowork/chat behavior. [[lines 5533-5576](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/settings-reference.md?plain=1#L5533)] [[Source](https://code.claude.com/docs/en/settings-reference#requiredminimumversion)]
* HTML preview script setting requires Desktop v5.1231.0 (Browser pane) / v7.37095.0 (file pane). [[line 5027](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/settings-reference.md?plain=1#L5027)] [[Source](https://code.claude.com/docs/en/settings-reference#disableremotepreviewscripts)]
* `enforceAnthropicSignIn` interplay with Enterprise Admin Console sign-in; fetch-before-start behavior clarified. [[lines 5339-5840](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/settings-reference.md?plain=1#L5339)] [[Source](https://code.claude.com/docs/en/settings-reference#enforceanthropicsignin)]

#### [skills](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/skills.md) [[Source](https://code.claude.com/docs/en/skills)]

* New "Pre-approve tools for a skill" details: `allowed-tools` grant clears after the invoking turn in the main conversation, doesn't block other tools, and auto mode can still block listed commands; accepts a string or YAML list. [[lines 429-642](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/skills.md?plain=1#L642)] [[Source](https://code.claude.com/docs/en/skills#frontmatter-reference)]
* Arguments with no placeholder are appended as `ARGUMENTS: <input>`. [[line 700](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/skills.md?plain=1#L700)] [[Source](https://code.claude.com/docs/en/skills#pass-arguments-to-skills)]

#### [routines](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/routines.md) [[Source](https://code.claude.com/docs/en/routines)]

* Desktop: choose **Cloud** from the Local/Cloud menu to reach the New scheduled task page. [[line 141](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/routines.md?plain=1#L141)] [[Source](https://code.claude.com/docs/en/routines#full-page-form)]

#### [sandboxing](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/sandboxing.md) [[Source](https://code.claude.com/docs/en/sandboxing)]

* How to verify an excluded-command entry matches: look for "unsandboxed" in the permission prompt title. [[line 343](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/sandboxing.md?plain=1#L343)] [[Source](https://code.claude.com/docs/en/sandboxing#run-commands-outside-the-sandbox-with-excludedcommands)]

#### [sessions](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/sessions.md) [[Source](https://code.claude.com/docs/en/sessions)]

* Resume restores compaction summary context; don't repeat launch flags when reopening background sessions. [[lines 45-56](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/sessions.md?plain=1#L45)] [[Source](https://code.claude.com/docs/en/sessions#what-a-resumed-session-restores)]

#### [memory](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/memory.md) [[Source](https://code.claude.com/docs/en/memory)]

* The size limit applies only to `MEMORY.md`; CLAUDE.md files over 4 MiB are skipped. [[line 554](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/memory.md?plain=1#L554)] [[Source](https://code.claude.com/docs/en/memory#how-it-works)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* Use `claude --safe-mode` to check whether customizations trigger model fallback. [[line 619](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/claude-code/model-config.md?plain=1#L619)] [[Source](https://code.claude.com/docs/en/model-config#check-what-triggered-fallback)]

-----

## API changes

### New Documents

None.

### Changed documents

#### [agents-and-tools/tool-use/build-a-tool-using-agent](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/agents-and-tools/tool-use/build-a-tool-using-agent.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/build-a-tool-using-agent)]

* Java example now shows an optional nested `Recurrence` field with `Optional`, `@Schema(allowableValues)` enum, and class description. [[lines 3656-3722](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/agents-and-tools/tool-use/build-a-tool-using-agent.md?plain=1#L3656-L3722)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/build-a-tool-using-agent#ring-5-the-tool-runner-sdk-abstraction)]

#### [agents-and-tools/tool-use/text-editor-tool](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/agents-and-tools/tool-use/text-editor-tool.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool)]

* Backup example rewritten in all languages: backups go to a separate `backup_dir` outside Claude-editable directories with unique names and restricted permissions. [[lines 1881-1967](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/agents-and-tools/tool-use/text-editor-tool.md?plain=1#L1881-L1967)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool#follow-implementation-best-practices)]
* Verification example runs `python3 -I -m py_compile` and reports failures. [[lines 2128-2250](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/agents-and-tools/tool-use/text-editor-tool.md?plain=1#L2128-L2250)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/text-editor-tool#follow-implementation-best-practices)]

#### [build-with-claude/mid-conversation-effort-example](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/build-with-claude/mid-conversation-effort-example.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-effort-example)]

* Bash tool runner now unsets `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` and skips `~/.bashrc` in every language. [[lines 902-1356](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/build-with-claude/mid-conversation-effort-example.md?plain=1#L902)] [[Source](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-effort-example#run-the-bash-tool-locally)]

#### [build-with-claude/structured-outputs](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/build-with-claude/structured-outputs.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)]

* TypeScript and Java examples completed with a full email-extraction schema and sample output. [[lines 901-1114](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/build-with-claude/structured-outputs.md?plain=1#L901)] [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs#using-a-raw-json-schema)]

#### [manage-claude/admin-api-keys](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/admin-api-keys.md) [[Source](https://platform.claude.com/docs/en/manage-claude/admin-api-keys)]

* New section on creating a parent-organization `read:analytics` key (Centralized Management beta, requires a Claude Enterprise child org). [[line 229](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/admin-api-keys.md?plain=1#L229)] [[Source](https://platform.claude.com/docs/en/manage-claude/admin-api-keys#create-a-key-for-a-parent-organization)]

#### [manage-claude/enterprise-frontier-safeguards/external-storage](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage)]

* Legacy ZDR workspaces must attach buckets in the Claude Console; bucket selection and attach timing guidance; wait 10 more minutes after first object arrives before relying on storage. [[lines 632-1934](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md?plain=1#L632)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage#use-your-storage-destination-in-a-workspace)]
* Creating a workspace with a bucket attached via `inference_data_privacy`; `grant_required` handling. [[lines 863-867](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md?plain=1#L863-L867)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage#create-a-workspace-with-your-bucket-already-attached)]

#### [manage-claude/enterprise-frontier-safeguards/external-storage-manage](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage-manage.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage-manage)]

* Don't resend a create request that returns `workspace_created_incomplete`; update the workspace named in `error.details.workspace_id`. [[line 675](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage-manage.md?plain=1#L675)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage-manage#troubleshooting)]

#### [manage-claude/enterprise-frontier-safeguards/faq](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/enterprise-frontier-safeguards/faq.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/faq)]

* EFS access doesn't enable it per workspace; new timing row for new workspaces using customer-owned storage. [[lines 37-141](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/enterprise-frontier-safeguards/faq.md?plain=1#L37)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/faq#data-and-retention)]

#### [manage-claude/usage-cost-analytics-api](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/usage-cost-analytics-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api)]

* New "Report across a parent organization" section: `group_by[]=organization_id` and `organization_ids[]` parameters, multi-language examples, and caveats (departed orgs and HIPAA-ready orgs excluded). [[lines 793-945](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/usage-cost-analytics-api.md?plain=1#L793-L945)] [[Source](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api#report-across-a-parent-organization)]
* Dimensions not applicable to an organization type return `null`. [[line 265](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/usage-cost-analytics-api.md?plain=1#L265)] [[Source](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api#how-results-are-shaped)]

#### [manage-claude/usage-cost-api](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/usage-cost-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/usage-cost-api)]

* Enterprise parent organizations use the Analytics API key as the only path to this data. [[line 45](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/usage-cost-api.md?plain=1#L45)] [[Source](https://platform.claude.com/docs/en/manage-claude/usage-cost-api#which-api-do-you-need)]

#### [manage-claude/user-profiles/attribute-requests](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/user-profiles/attribute-requests.md) [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/attribute-requests)]

* Additional guidance added on credential rules for creating and managing user profiles. [[line 389](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/user-profiles/attribute-requests.md?plain=1#L389)] [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/attribute-requests#if-a-workspace-has-a-user-profile-attached)]

#### [manage-claude/user-profiles/manage-profiles](https://github.com/gpambrozio/ClaudeDocs/blob/41a19fb9dd406be98337d2c3946498d710135781/docs-md/api/manage-claude/user-profiles/manage-profiles.md) [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/manage-profiles)]

* Expanded with additional management details (17 added lines).
