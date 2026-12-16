# [Claude docs changes for December 16th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa)]

## Executive Summary
- Claude Code 2.1.349 adds opt-in MCP server event subscriptions, a built-in Claude Platform docs-search plugin, and a sign-in prompt when an MCP server or connector needs authentication mid-task
- `/ship` and `/steward` now work with GitLab, Bitbucket, and Azure DevOps (including self-hosted servers), not just GitHub, and the `/ship` docs were substantially rewritten
- New API docs cover MCP tunnels (Claude Enterprise and Claude Platform), "Sign in with Claude" for OAuth apps and connectors, and a Telemetry Destinations admin API
- A Rust SDK page was added, and Rust examples now appear across many API pages
- Sandbox and permission behavior changed: network requests to unallowed sites fail at once with a follow-up prompt, and auto mode's classifier now reviews more shell commands

## New Claude Code versions

### [2.1.349](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/versions/2.1.349.md)

#### New features

* Subscribe to events from MCP servers (opt-in beta on Pro, Max and Ultra)
* Built-in Claude Platform plugin that searches the Claude API docs as you build (Pro, Max, Ultra; interactive sessions; can be turned off in `/plugin`)
* Sign-in prompt when an MCP server or claude.ai connector asks for authentication during a tool call
* New `CLAUDE_CODE_WEB_SEARCH_MODEL` variable to choose the model that runs web searches
* VS Code: new `full` option for `claudeCode.transcriptWidth`, and a notice when `~/.claude/CLAUDE.md` stops loading because `CLAUDE_CONFIG_DIR` is set

#### Existing feature improvements

* Auto mode (direct Anthropic connection) now also asks about a command it blocked in a subagent once the subagent finishes
* Cloud, `-p` and Agent SDK sessions: Claude can keep waiting for or resume a background command that hit the two-hour limit. The same applies to commands stopped because memory ran low
* Sandbox network prompt changed: a command to an unallowed site fails at once, and a card asks after the turn (`Ctrl+X O` allows for the session, `Ctrl+X Y` always)
* Default limit on concurrent subagents raised from 20 to 64 (32 with 4 GB of memory or less); configurable with `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`
* Commands with a long `sleep` now run instead of being blocked, and move to the background at their timeout or when you send a message
* Sandboxed sessions on macOS and Linux run shell startup files in an empty folder, so project-only aliases and functions don't load. They now ask before running a variable-setting Bash command outside the sandbox
* Interactive sessions no longer load uninstalled plugins from a project's `enabledPlugins`, and startup no longer downloads plugins when only the project declares the marketplace
* `git status`, `diff` and `log` now ask first, except in auto mode where you trust a folder inside the repository
* OpenTelemetry: `api_request` events are now emitted for stopped, retried, background and billed auto-mode requests, with a new `request_status` field. `cost_usd` is per attempt
* `/design-sync` publishes only to Design System artifacts. `/design-login`, `/design consent` and `/design revoke` were removed
* Self-hosted runner (breaking): sessions without workspace trust ignore a repository agent named like a built-in one such as `Explore`
* Windows: faster startup after a restart (x64)

#### Major bug fixes

* Fixed long Bash commands being blocked or prompted because a quoted heredoc mentions a denied command (regression in 2.1.347)
* Fixed messages failing on Bedrock and Google Cloud's Agent Platform when `deniedModels` blocked Sonnet and no Opus model was available
* Fixed a resumed session sometimes re-running a command or edit after a crash
* Fixed unicode escapes such as `é` being turned into characters in files, edits and commands
* Fixed an MCP server losing all its tools when one tool is malformed, and MCP sign-in not requesting the scope the server names
* Fixed `PreToolUse` hooks deferring several tool calls in one response losing calls in `-p` and SDK sessions
* Fixed Ctrl+C at an idle prompt permanently stopping background agents
* Fixed subagents losing a very large starting prompt to auto-compaction
* Fixed skills and agents not loading from trusted folders listed in `permissions.additionalDirectories` in `.claude/settings.local.json`
* Fixed `context: fork` skills sometimes returning "Skill execution completed" instead of their last text
* Fixed `claude plugin test` losing the end of long reports, and `/web-setup` uploading a non-renewable GitHub CLI token
* Linux: fixed Claude Code exhausting system file watches ("No space left on device")
* macOS: fixed a closed-lid MacBook resending the same long request at each short wake

### [2.1.350](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/versions/2.1.350.md)

#### Major bug fixes

* Bug fixes and reliability improvements

-----

## Claude Code changes

Most Claude Code pages were also touched by in-site link rewriting (links now point to local `.md` files); those changes are omitted below.

### Changed documents

#### [auto-mode-classifier-billing](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/auto-mode-classifier-billing.md) [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing)]

* Updated billing details for auto mode classifier checks (17 lines changed).

#### [cloud-environments](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/cloud-environments.md) [[Source](https://code.claude.com/docs/en/cloud-environments)]

* New "Set up an environment with Claude" section: a **Set up with Claude** button proposes environment settings on a card you accept. Setup scripts run as root, and keys are entered in a form that saves them as network secrets. [[lines 84-97](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/cloud-environments.md?plain=1#L84-L97)] [[Source](https://code.claude.com/docs/en/cloud-environments#set-up-an-environment-with-claude)]
* Clarified where environments are listed in the UI depending on the message box position. [[lines 72-80](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/cloud-environments.md?plain=1#L72-L80)] [[Source](https://code.claude.com/docs/en/cloud-environments#configure-your-environment)]
* Environment values are read into ordinary environment variables, except model provider credentials such as `ANTHROPIC_API_KEY`. [[line 110](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/cloud-environments.md?plain=1#L110)] [[Source](https://code.claude.com/docs/en/cloud-environments#set-environment-variables)]

#### [commands](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/commands.md) [[Source](https://code.claude.com/docs/en/commands)]

* Intro reorganized into sections: first session, during a task, run work in parallel, before you ship, between sessions, when something is wrong. [[lines 31-52](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/commands.md?plain=1#L31-L52)] [[Source](https://code.claude.com/docs/en/commands#first-session-in-a-repo)]
* New `/notifications` command lists session notifications such as an expiring login or an MCP server needing sign-in (gradual rollout, v2.1.348+). [[line 140](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/commands.md?plain=1#L140)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]
* `/design consent`, `/design revoke` and `/design-login` removed in v2.1.349 because standalone Claude Design has closed. [[line 106](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/commands.md?plain=1#L106)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* Added `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` for self-hosted runners, so nested `claude -p` runs share the session's ID and transcript.
* Added `CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS` to show invisible characters as codes such as `<U+200B>`.
* Clarified `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` and `CLAUDE_CODE_SYNC_SKILLS_WAIT_TIMEOUT_MS`.

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Expanded error troubleshooting entries (72 lines changed).

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* `"defer"` behavior rewritten: in the main conversation of an interactive terminal session it falls through to the normal permission flow. A new "Defer several tool calls in one response" section explains that only the first deferred call stays pending and the others are refused with a retry notice.
* Stop hook `reason` is no longer described as required, with a clearer example.
* ConfigChange `skills` matcher now covers Markdown files in user or project `.claude/skills/`, `.claude/commands/` and `.claude/agents/`.
* Removed the `idle_prompt` notification row.
* `PermissionRequest` note simplified: supports `command`, `http`, `mcp_tool` and `prompt` hooks.

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* New "Add a scope the server asks for" section for 403 `insufficient_scope` errors. [[line 410](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/mcp.md?plain=1#L410)] [[Source](https://code.claude.com/docs/en/mcp#failed-first-connections)]
* Discovery cache notes: requires v2.1.221+, `MCP_DISCOVERY_CACHE=0` opts out of the rollout, and a per-server `discoveryCache` field excludes one server. [[line 281](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/mcp.md?plain=1#L281)] [[Source](https://code.claude.com/docs/en/mcp#server-status-detail)]
* Schema rejection handling: Claude Code removes some or all of a rejected tool schema and resends.
* MCP skills: typed skill commands and Remote Control can load a skill without approval. Admins can turn off a connector's **Skills from this connector** switch. Skills from connectors are rolling out gradually in local Desktop sessions.
* Removed the Asana SSE example.

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* Model configuration updates (26 lines changed).

#### [monitoring-usage](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/monitoring-usage.md) [[Source](https://code.claude.com/docs/en/monitoring-usage)]

* New `request_status` attribute on `api_request` events (`cancelled` or `failed`) from v2.1.349. [[line 955](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/monitoring-usage.md?plain=1#L955)] [[Source](https://code.claude.com/docs/en/monitoring-usage#api-request-event)]
* Spans record `request_id` of the final attempt, and multiple `api_request` events per retried request are explained. [[lines 317-329](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/monitoring-usage.md?plain=1#L317-L329)] [[Source](https://code.claude.com/docs/en/monitoring-usage#span-attributes)]
* From v2.1.348, third-party plugin and skill names can appear verbatim when `OTEL_LOG_TOOL_DETAILS` is unset. [[lines 782-785](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/monitoring-usage.md?plain=1#L782-L785)] [[Source](https://code.claude.com/docs/en/monitoring-usage#cost-counter)]
* The code-edit decision metric and `tool_decision` event now cover permission-mode, rule and hook decisions, but not most calls refused by deny rules. [[line 806](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/monitoring-usage.md?plain=1#L806)] [[Source](https://code.claude.com/docs/en/monitoring-usage#code-edit-tool-decision-counter)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* In auto mode, the classifier can review file-reading and untraceable commands instead of prompting, depending on connection type and server-side review. [[line 57](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/permission-modes.md?plain=1#L57)] [[Source](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves)]
* The sandbox's auto-allow mode can approve some removals inside inline scripts outside plan mode and (from v2.1.345) auto mode. [[line 864](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/permission-modes.md?plain=1#L864)] [[Source](https://code.claude.com/docs/en/permission-modes#critical-paths)]
* Updated instructions for switching modes on claude.ai/code and mobile (**+** menu, **Permission mode**). [[lines 258-276](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/permission-modes.md?plain=1#L258-L276)] [[Source](https://code.claude.com/docs/en/permission-modes#switch-permission-modes)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* `env` application timing clarified: `--settings` applies only at startup, and user and managed settings re-apply in running local sessions. [[line 2581](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/settings-reference.md?plain=1#L2581)] [[Source](https://code.claude.com/docs/en/settings-reference#when-claude-code-applies-env-values)]
* `theme` default is `"auto"` until first-run setup completes, then `"dark"`. [[line 3383](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/settings-reference.md?plain=1#L3383)] [[Source](https://code.claude.com/docs/en/settings-reference#theme)]
* Sandbox credential proxy re-signs only AWS STS `GetCallerIdentity` calls unless the host is in `injectHosts`. [[line 2131](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/settings-reference.md?plain=1#L2131)] [[Source](https://code.claude.com/docs/en/settings-reference#sandboxcredentialsawspairs)]
* Hook-disabling and skill override notes refined. Synced skills can move to a `.trash/` folder. `pathPattern` example clarified.

#### [ship-command](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/ship-command.md) [[Source](https://code.claude.com/docs/en/ship-command)]

* `/ship` and `/steward` now work on GitHub, GitLab, Bitbucket and Azure DevOps, including self-hosted servers. [[line 21](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/ship-command.md?plain=1#L21)] [[Source](https://code.claude.com/docs/en/ship-command#get-a-pull-request-ready-with-ship-and-steward)]
* The Prerequisites section became "Set up /ship and /steward", with host-specific token steps, such as a GitLab `api` scope token and a Bitbucket sign-in dialog. [[line 44](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/ship-command.md?plain=1#L44)] [[Source](https://code.claude.com/docs/en/ship-command#set-up-ship-and-steward)]
* Added guidance for opening a pull request yourself in multi-remote GitLab, Bitbucket and Azure DevOps clones.

#### [ship-command-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/ship-command-troubleshooting.md) [[Source](https://code.claude.com/docs/en/ship-command-troubleshooting)]

* Expanded troubleshooting to cover non-GitHub hosts.

#### [sub-agents](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/sub-agents.md) [[Source](https://code.claude.com/docs/en/sub-agents)]

* Updated subagent documentation, including concurrency limits (15 lines changed).

#### [ultrareview](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/ultrareview.md) [[Source](https://code.claude.com/docs/en/ultrareview)]

* Updated ultrareview details (19 lines changed).

#### [web-quickstart](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/claude-code/web-quickstart.md) [[Source](https://code.claude.com/docs/en/web-quickstart)]

* Updated setup flow, including that `/web-setup` now opens the GitHub connection page (19 lines changed).

-----

## API changes

Most API pages were also touched by link rewriting and by added Rust SDK examples.

### New Documents

#### [Claude Enterprise MCP tunnels (claude-enterprise/*)](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/agents-and-tools/mcp-tunnels/claude-enterprise/overview.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-enterprise/overview)]

A new 27-page guide for MCP tunnels in Claude Enterprise, which lets members use private MCP servers from claude.ai as custom connectors. Access is by request through your Anthropic account team. It covers setup (including Docker Compose), certificates and CA replacement, forward proxy, network requirements, OAuth, limits, maintenance, repairs, security, incident response (compromise and leak), migration from the research preview, and troubleshooting.

#### [MCP tunnels on Claude Platform](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/agents-and-tools/mcp-tunnels/claude-platform/overview.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/claude-platform/overview)]

Research-preview guide for calling private MCP servers from Claude Managed Agents or the Messages API, using the `mcp-client-2026-09-15` beta header.

#### [Telemetry Destinations](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/api/organization/telemetry_destinations.md) [[Source](https://platform.claude.com/docs/en/api/organization/telemetry_destinations)]

New Organization API reference for registering OpenTelemetry destinations (create, list, retrieve, update, delete, test) and attaching them to workspaces. An organization can have at most 10 destinations. The endpoints were also added to the organization API page.

#### [Rust](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/cli-sdks-libraries/sdks/rust.md) [[Source](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust)]

Beta Rust SDK guide: installation with `cargo add anthropic`, async calls, typed requests and responses, and streaming helpers.

#### [Sign in with Claude (sign-in-with-claude*, sign-in-from-your-connector*)](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/manage-claude/oauth-apps/sign-in-with-claude.md) [[Source](https://platform.claude.com/docs/en/manage-claude/oauth-apps/sign-in-with-claude)]

Beta docs on adding Claude as a sign-in option for your app or connector: setup, flow, connections, scopes, tokens and claims, ID token signatures, and sign-up from a connector (`idp_hint=claude`), with a test page.

#### [Microsoft Foundry Data Handling](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/manage-claude/microsoft-foundry-data-handling.md) [[Source](https://platform.claude.com/docs/en/manage-claude/microsoft-foundry-data-handling)]

Data use terms, account identifiers, retention settings, legacy zero data retention and HIPAA readiness for Claude via Microsoft Foundry (Hosted on Azure and Hosted on Anthropic).

#### [Safety Cases Api Troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/safety-cases-api-troubleshooting)]

Symptom-based fixes for failing Safety Cases API requests, such as 400 errors from the Compliance API being off or a missing `anthropic-version` header, and for flagged messages you can't read.

#### [Sandbox Files](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/managed-agents/self-hosted/sandbox-files.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/sandbox-files)]

How to move files in and out of self-hosted Managed Agents sandboxes (working directory `/workspace` on Kubernetes and Docker Compose), how long files last, and preparing for the 1-hour sandbox limit.

### Changed documents

#### [MCP tunnels overview](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/agents-and-tools/mcp-tunnels/overview.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview)]

* The overview was slimmed down. Research-preview feature metadata moved to the new per-product Claude Platform page, and the page now points to the Claude Enterprise and Claude Platform guides.

#### [Plugins api](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/manage-claude/plugins-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/plugins-api)]

* Added a Rust example using the `admin` cargo feature and `client.beta().organization()`. [[lines 170-191](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/manage-claude/plugins-api.md?plain=1#L170-L191)] [[Source](https://platform.claude.com/docs/en/manage-claude/plugins-api#quick-start)]

#### [Spend limits api](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/manage-claude/spend-limits-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/spend-limits-api)]

* Added a Rust example. [[lines 171-192](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/manage-claude/spend-limits-api.md?plain=1#L171-L192)] [[Source](https://platform.claude.com/docs/en/manage-claude/spend-limits-api#quick-start)]

#### [Handling stop reasons](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/build-with-claude/handling-stop-reasons.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)]

* Added a Rust example. Rust examples were added the same way to many other API pages. [[lines 208-220](https://github.com/gpambrozio/ClaudeDocs/blob/a739fce4a1e8b31ca9d9ced4eb5423b16689efaa/docs-md/api/build-with-claude/handling-stop-reasons.md?plain=1#L208-L220)] [[Source](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons#end_turn)]
