# [Claude docs changes for December 4th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/cc815449a259c04ddb6fa3875911d8e2ea073991) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/cc815449a259c04ddb6fa3875911d8e2ea073991)]

## Executive Summary
- Claude Code 2.1.336 and 2.1.337 add Enterprise Admin Console support (managed hooks, status line, Bedrock/Vertex/Foundry base URLs, IdP sign-in). Both versions also bring many memory, performance and stability fixes.
- The new Anthropic Terraform provider (beta) has its own docs section. Managed Agents pages (agents, environments, vaults, deployments, tools and others) now include Terraform examples.
- Computer use in Claude Code is now in beta for Team and Enterprise plans, and an Owner must enable it. Claude Code also asks "Turn on computer use?" in-session.
- Inference hooks gain "file checks" (beta): your AI security server can allow or deny files uploaded on claude.ai before they are stored.
- Status line `used_percentage` now counts against the auto-compact window. Mods gain test options and an exit code for non-interactive `command.run`.

## New Claude Code versions

### [2.1.336](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/versions/2.1.336.md)

#### New features

* Enterprise Admin Console organizations: managed hooks and a status line are applied, base URLs are supported for Bedrock, Mantle, Google Cloud's Agent Platform and Foundry, and identity-provider sign-in works for a Bedrock proxy via `/login`
* New `allowedAdminConsoleOrgUUIDs` managed setting (unlike `forceLoginOrgUUID`, it still allows API keys and tokens)
* New `/status` rows for Admin Console organizations
* Answer an in-process agent teammate's permission prompt from Remote Control
* Search in the `/help` command lists
* Clickable file names and labelled links in Claude Desktop's terminal (macOS and Linux)
* Mods: `$.process.open` for long-lived child processes and `view.isScrolledBack`
* `claude plugin validate` warns about plugins with files in `bin/` (claude.ai refuses them); `--strict` fails on them
* New env vars: `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`, `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`, `CLAUDE_CODE_WEBFETCH_SILENCE_MS`
* A line now says when automatic compaction gives up
* The Artifact tool's list shows when you last opened each artifact
* VS Code: "Try again" and "Sign in again" on sign-in errors, a "Request" control on MCP tool rows, and "Open in editor" for image previews

#### Existing feature improvements

* Lower memory use in resumed sessions, sessions with many MCP servers, Remote Control, long `claude -p`/SDK sessions and `/usage`
* Faster Glob in large repositories when the pattern names a folder
* WebFetch gives up after 30 seconds without data
* Status line `used_percentage` and `remaining_percentage` now count against the auto-compact window, like `/context`
* Auto mode reviews more Bash and PowerShell commands
* `/model` omits retired models, except the one in use
* Answering No at the `--add-dir` trust prompt now starts the session without that directory
* Bedrock in AWS GovCloud with no base URL uses FIPS endpoints in Admin Console organizations
* `/plugin` hides Configure options when the only choice is the default
* Updated computer use safety rules on macOS (more clicks refused, some apps view-only)

#### Major bug fixes

* Fixed freezes with very large diffs, slow `git status`, large worktree removal and hundreds of artifact documents
* Fixed several Remote Control and cloud session problems: large messages never arriving, lost messages, rejected uploads, repeated work after restart
* Fixed `claude plugin update` failing without SSH (now falls back to HTTPS) and wrongly reporting "latest version"
* Fixed a regression in 2.1.335 where a session could stop answering prompts silently
* Fixed Windows issues: processes continuing after a Bash stop, an endless loop in Desktop Code sessions
* Fixed `/login` being wrongly suggested in Admin Console organizations
* Fixed cloud scheduled tasks shifting an hour at daylight saving changes
* Fixed old tool results staying in memory after `/clear` and compaction

### [2.1.337](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/versions/2.1.337.md)

#### New features

* `/plugin install <git address>` installs a plugin from a `git@`, `https://` or `owner/repo` address and uses it right away
* "Run in background" for a running skill in Desktop, cloud and Remote Control sessions (`background: false` in frontmatter opts out)
* Mods: `overflowY="scroll"` panes, unbound chords in `ui.key`, a spinner for `Progress`, clickable file paths in Markdown, and picture-card `Button`s
* Hooks receive `built_in` in MCP server details

#### Existing feature improvements

* Auto mode: clearer messages when its safety check is refused on gateways, cloud providers and self-hosted runners. It also reads short replies like "yes" together with Claude's question in more sessions.
* `claude -p` and SDK runs now end with `is_error: true` and exit 1 when auto mode could not check an action (opt out with `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1`)
* Plugins installed in another terminal or by a SessionStart hook load in an open session without `/reload-plugins`
* Better detection of damaged streamed replies, and MCP tools can be reloaded after compaction on third-party providers
* Warnings, errors and notices start with a ∷ mark
* Compact dialogs, clearer permission prompts, consistent key hints
* Lower memory use in terminal, desktop and VS Code sessions
* `claude plugin configure`/`install --config` refuse options for plugins your organization blocks
* `allowedMcpServers` no longer blocks Claude Code's own Artifacts server

#### Major bug fixes

* Fixed truncated long Bash commands in Git Bash on Windows
* Fixed a resumed self-hosted runner session getting no branch when git refuses the push

-----

## Claude Code changes

### Changed documents

#### [claude-projects](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/claude-projects.md) [[Source](https://code.claude.com/docs/en/claude-projects)]

* New section on moving a claude.ai chat or cloud session into a project with **Move to project**. The original is archived, and the doc covers how to find or delete it. [[lines 125-126](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/claude-projects.md?plain=1#L125-L126)] [[lines 146-160](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/claude-projects.md?plain=1#L146-L160)] [[Source](https://code.claude.com/docs/en/claude-projects#start-from-an-existing-session)]
* The thread limitations were updated to point to Move to project. [[line 565](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/claude-projects.md?plain=1#L565)] [[Source](https://code.claude.com/docs/en/claude-projects#limitations)]

#### [computer-use](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/computer-use.md) [[Source](https://code.claude.com/docs/en/computer-use)]

* Computer use is no longer a research preview. It is available on Pro, Max and Ultra, and in beta on Team and Enterprise (v2.1.336+, with an Owner enabling it). [[line 7](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/computer-use.md?plain=1#L7)] [[Source](https://code.claude.com/docs/en/computer-use#let-claude-use-your-computer-from-the-cli)]
* Documents the in-session "Turn on computer use?" prompt and its Turn on / Not now / Turn off answers. [[lines 37-56](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/computer-use.md?plain=1#L37-L56)] [[Source](https://code.claude.com/docs/en/computer-use#enable-computer-use)]
* New troubleshooting items for Team and Enterprise (update version, Owner must enable). [[lines 205-206](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/computer-use.md?plain=1#L205-L206)] [[Source](https://code.claude.com/docs/en/computer-use#computer-use-doesnt-appear-in-mcp)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Reworded VS Code/wrapper error messages ("Claude Code didn't finish starting in time", "The connection to Claude Code ended…", "Claude Code couldn't start…"), keeping the old wording for earlier versions. [[lines 517-534](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/errors.md?plain=1#L517-L534)] [[lines 5942-6036](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/errors.md?plain=1#L5942-L6036)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]

#### [feature-availability](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/feature-availability.md) [[Source](https://code.claude.com/docs/en/feature-availability)]

* Computer use is now "Owner-enabled" on Team and Enterprise. [[line 346](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/feature-availability.md?plain=1#L346)] [[Source](https://code.claude.com/docs/en/feature-availability#availability-by-subscription-plan)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* `enabledMcpServers` now links to the computer use enable steps. [[line 330](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/mcp.md?plain=1#L330)] [[Source](https://code.claude.com/docs/en/mcp#disable-a-server-without-removing-it)]
* MCP tasks: a call can become a task only if the server also decides to start one. Calls from a claude.ai chat's main conversation omit the extension for MCP App view tools. [[lines 541-705](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/mcp.md?plain=1#L541-L705)] [[Source](https://code.claude.com/docs/en/mcp#what-a-call-needs-to-become-an-mcp-task)]
* Task `taskId` limit raised from 128 to 1,024 characters (v2.1.332+). [[line 697](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/mcp.md?plain=1#L697)] [[Source](https://code.claude.com/docs/en/mcp#answer-the-call-with-a-task)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* Auto-compact docs no longer say the status line percentage counts against the full 1M window. [[line 960](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/model-config.md?plain=1#L960)] [[Source](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)]

#### [plugins/mods/api](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/plugins/mods/api.md) [[Source](https://code.claude.com/docs/en/plugins/mods/api)]

* New section on setting the exit code of a non-interactive run by returning `exitCode` (0-255) from `command.run`. [[lines 41-44](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/plugins/mods/api.md?plain=1#L41-L44)] [[Source](https://code.claude.com/docs/en/plugins/mods/api#set-the-exit-code-of-a-non-interactive-run)]
* `$.fs.list` entries now include `mtimeMs`. [[line 431](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/plugins/mods/api.md?plain=1#L431)] [[Source](https://code.claude.com/docs/en/plugins/mods/api#reach-files-processes-and-the-network)]

#### [plugins/mods/events](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/plugins/mods/events.md) [[Source](https://code.claude.com/docs/en/plugins/mods/events)]

* `turn.complete` now has `e.reason` (`answer`, `aborted`, `refusal`, `error`). [[line 315](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/plugins/mods/events.md?plain=1#L315)] [[Source](https://code.claude.com/docs/en/plugins/mods/events#follow-a-turn)]

#### [plugins/mods/test](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/plugins/mods/test.md) [[Source](https://code.claude.com/docs/en/plugins/mods/test)]

* New "Pass options to a test" section: `test(name, { timeoutMs, options }, body)` sets the timeout and `userConfig` values. [[lines 197-215](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/plugins/mods/test.md?plain=1#L197-L215)] [[Source](https://code.claude.com/docs/en/plugins/mods/test#pass-options-to-a-test)]
* The `turn.complete` stub and firing example now include `reason`. [[line 179](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/plugins/mods/test.md?plain=1#L179)] [[Source](https://code.claude.com/docs/en/plugins/mods/test#look-up-what-a-stub-returns)]

#### [statusline](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/statusline.md) [[Source](https://code.claude.com/docs/en/statusline)]

* `used_percentage` is now measured against the auto-compact window (or `context_window_size` when auto-compact is off), not input tokens only. `remaining_percentage` is 100 minus it. [[lines 194-195](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/statusline.md?plain=1#L194-L195)] [[line 378](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/statusline.md?plain=1#L378)] [[Source](https://code.claude.com/docs/en/statusline#available-data)]

#### [vs-code](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/vs-code.md) [[Source](https://code.claude.com/docs/en/vs-code)]

* Archived sessions can be restored by opening them and sending a prompt (v2.1.336+). [[line 303](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/vs-code.md?plain=1#L303)] [[Source](https://code.claude.com/docs/en/vs-code#resume-past-conversations)]
* Troubleshooting for dictation and the Web tab behind a TLS-inspecting proxy, with a new "Add your proxy's CA certificate" section. [[lines 1019-1024](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/vs-code.md?plain=1#L1019-L1024)] [[lines 1133-1141](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/vs-code.md?plain=1#L1133-L1141)] [[Source](https://code.claude.com/docs/en/vs-code#fix-common-issues)]
* Error message names were updated to the new wording. [[line 1022](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/claude-code/vs-code.md?plain=1#L1022)] [[Source](https://code.claude.com/docs/en/vs-code#fix-common-issues)]

-----

## API changes

### New Documents

#### [api/beta/organization/analytics/projects](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/api/beta/organization/analytics/projects.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/analytics/projects)]

New Admin API reference for project analytics, including a "List" endpoint (`analytics/projects/list`) and a project creator actor type.

#### [cli-sdks-libraries/sdks/terraform](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/cli-sdks-libraries/sdks/terraform.md) [[Source](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/terraform)]

Beta Anthropic Terraform provider overview: install it, sign in and apply a first configuration to manage Claude Platform resources (workspaces, service accounts, WIF issuers and rules, Managed Agents resources) as code. Three companion pages cover [authentication](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/cli-sdks-libraries/sdks/terraform/authentication.md), [behavior](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/cli-sdks-libraries/sdks/terraform/behavior.md) and [operations](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/cli-sdks-libraries/sdks/terraform/operations.md), such as pinning the provider release with a lock file.

#### [manage-claude/inference-hooks-file-checks](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/manage-claude/inference-hooks-file-checks.md) [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-file-checks)]

Beta file checks for Inference hooks (Claude Enterprise). Before a file uploaded on claude.ai is stored or reaches Claude, a "file frame" with its metadata, sensitivity labels and member ID goes to your AI security server, which allows or denies it. Some plans, such as HIPAA-ready Enterprise, can't use it.

### Changed documents

#### [api/beta/organization/analytics](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/api/beta/organization/analytics.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/analytics)]

* Adds project analytics types, such as the project creator actor.

#### [api/beta/organization/external_storage](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/api/beta/organization/external_storage.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/external_storage)]

* New `storage_capacity_reached` error (HTTP 400) and its details type. [[lines 2633-2642](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/api/beta/organization/external_storage.md?plain=1#L2633-L2642)] [[Source](https://platform.claude.com/docs/en/api/beta/organization/external_storage#beta-storage-capacity-reached-error-details)]

#### [api/compliance (activities, apps/sessions/remote/messages)](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/api/compliance/apps/sessions/remote/messages.md) [[Source](https://platform.claude.com/docs/en/api/compliance/apps/sessions/remote/messages)]

* Compliance API reference was regenerated with large edits to the activities pages. Remote session messages gain a `delivery` field describing messages received outside the session's own turns. The truncation flags also cover Claude Code's placeholder for content too large to store.

#### [api/messages](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/api/messages.md) [[Source](https://platform.claude.com/docs/en/api/messages)]

* `max_tokens` applies to each model call, so `usage.output_tokens` can exceed it with server tools. The same note was added to the beta, CLI and per-SDK messages pages. [[line 44](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/api/messages.md?plain=1#L44)] [[Source](https://platform.claude.com/docs/en/api/messages#body-parameters)]
* New `organization_url_fetch_disabled` error (400) when URL sources, `web_fetch` and `mcp_servers` are turned off for the organization. [[line 4509](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/api/messages.md?plain=1#L4509)] [[Source](https://platform.claude.com/docs/en/api/messages#errors)]

#### [build-with-claude/message-threads](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/build-with-claude/message-threads.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/message-threads)]

* New "How long a thread lasts" section: plan for 5 minutes, the API may set up to 1 hour, and on `thread_not_found` you should replay the conversation. [[lines 49-64](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/build-with-claude/message-threads.md?plain=1#L49-L64)] [[Source](https://platform.claude.com/docs/en/build-with-claude/message-threads#how-message-threads-work)]

#### [build-with-claude/pdf-support](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/build-with-claude/pdf-support.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/pdf-support)]

* PHP examples now fetch the PDF with Guzzle instead of `file_get_contents`, and the Ruby examples were fixed.

#### [cli-sdks-libraries/overview](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/cli-sdks-libraries/overview.md) [[Source](https://platform.claude.com/docs/en/cli-sdks-libraries/overview)]

* Adds the Terraform provider to the list of SDKs and tools.

#### [managed-agents (agent-setup, environments, github, mcp-connector, memory, multiagent-orchestration, permission-policies, skills, tools, tools-web-restrictions, vaults)](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/managed-agents/vaults.md) [[Source](https://platform.claude.com/docs/en/managed-agents/vaults)]

* Each page now has a Terraform tab, with examples using `anthropic_beta_agent`, `anthropic_beta_environment`, `anthropic_beta_vault` and similar resources. Vault credentials use ephemeral write-only variables (Terraform 1.11+).

#### [managed-agents/quickstart](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/managed-agents/quickstart.md) [[Source](https://platform.claude.com/docs/en/managed-agents/quickstart)]

* Adds a Terraform quickstart for the provider and agent resource. [[line 539](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/managed-agents/quickstart.md?plain=1#L539)] [[Source](https://platform.claude.com/docs/en/managed-agents/quickstart#create-your-first-session)]
* The CLI is now 2.16.0 and the Java SDK 3.17.0. [[line 93](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/managed-agents/quickstart.md?plain=1#L93)] [[Source](https://platform.claude.com/docs/en/managed-agents/quickstart#before-you-begin)]

#### [managed-agents/scheduled-deployments](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/managed-agents/scheduled-deployments.md) [[Source](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments)]

* Adds a Terraform example for an `anthropic_beta_deployment` with a cron schedule. [[line 244](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/managed-agents/scheduled-deployments.md?plain=1#L244)] [[Source](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments#create-a-scheduled-deployment)]

#### [manage-claude/inference-hooks-configuration](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/manage-claude/inference-hooks-configuration.md) [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-configuration)]

* Documents how to choose and configure file checks, plus the HIPAA limitation. The overview page was updated to match.

#### [manage-claude/inference-hooks-endpoint](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/manage-claude/inference-hooks-endpoint.md) [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint)]

* A third hook event, `file`, was added, with a new "The file frame" section. [[line 155](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/manage-claude/inference-hooks-endpoint.md?plain=1#L155)] [[lines 307-431](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/manage-claude/inference-hooks-endpoint.md?plain=1#L307-L431)] [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint#receive-a-request)]
* Clarified how tool results reach your server in Claude Code and Cowork. [[line 255](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/manage-claude/inference-hooks-endpoint.md?plain=1#L255)] [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint#the-tool-call-frame)]

#### [models/*/migration-guide (fable-5-2, haiku-5-5, opus-5-5, sonnet-5-5)](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/models/opus-5-5/migration-guide.md) [[Source](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide)]

* New prompts for the `/claude-api` skill: check what would break and have Claude explain the migration.

#### [release-notes/overview](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/release-notes/overview.md) [[Source](https://platform.claude.com/docs/en/release-notes/overview)]

* Dec 4: file checks for Inference hooks in beta. Dec 3: Terraform provider launched in beta.

#### [test-and-evaluate/develop-tests](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/test-and-evaluate/develop-tests.md) [[Source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)]

* The cosine similarity consistency examples now average over distinct pairs only, excluding self-comparisons. [[line 534](https://github.com/gpambrozio/ClaudeDocs/blob/cc815449a259c04ddb6fa3875911d8e2ea073991/docs-md/api/test-and-evaluate/develop-tests.md?plain=1#L534)] [[Source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests#example-evals)]
