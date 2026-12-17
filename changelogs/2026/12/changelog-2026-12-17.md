# [Claude docs changes for December 17th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3)]

## Executive Summary
- Self-hosted Claude Managed Agents gained a Files API, dynamic workflows, scheduled deployments and a `runc` sandbox option for Kubernetes, along with expanded upgrade, backup-restore and rollback guidance.
- The Claude Tag API now covers Access bundles. New pages show how to read and replace a bundle's GitHub repositories and plugins.
- Claude Code documents automatic model fallback chains, including a "Switched to <fallback> because <model> is not available" notice and a new opt-out variable.
- The Agent SDK secure-deployment guide warns about untrusted working directories. The HIPAA setup guide adds a section on restricting what Claude Code can reach from a developer's computer.
- Chat and session tags can now be included in Usage and Cost Analytics reports, and Compliance API session responses now return `tags`.

## New Claude Code versions

### [2.1.351](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/versions/2.1.351.md)

#### Major bug fixes

* Bug fixes and reliability improvements only (no specific changes listed)

-----

## Claude Code changes

### Changed documents

#### [agent-sdk/secure-deployment](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/agent-sdk/secure-deployment.md) [[Source](https://code.claude.com/docs/en/agent-sdk/secure-deployment)]

* New "Working directories you don't trust" section. Omitting `settingSources`, or including `"project"` or `"local"`, can run SessionStart hooks and start `.mcp.json` servers from the directory. Pass `settingSources: ["user"]` to skip them. [[lines 41-97](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/agent-sdk/secure-deployment.md?plain=1#L41-L97)] [[Source](https://code.claude.com/docs/en/agent-sdk/secure-deployment#working-directories-you-dont-trust)]

#### [approvals-policy](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/approvals-policy.md) [[Source](https://code.claude.com/docs/en/approvals-policy)]

* Added the `pr/diff_lines` fact and an expanded `pr/approved_by` description. [[lines 160-170](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/approvals-policy.md?plain=1#L160-L170)] [[Source](https://code.claude.com/docs/en/approvals-policy#if)]
* Conditional rules (`if`) need a companion rule with a `verdict`. Added an example where more than 50 changed files requires two approvers. [[lines 168-183](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/approvals-policy.md?plain=1#L168-L183)] [[Source](https://code.claude.com/docs/en/approvals-policy#if)]

#### [cloud-environments](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/cloud-environments.md) [[Source](https://code.claude.com/docs/en/cloud-environments)]

* Network secrets can't be edited. Delete and re-add one to change its hosts. Setup scripts need `with-network-secrets` before the command to send a secret. [[line 145](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/cloud-environments.md?plain=1#L145)] [[Source](https://code.claude.com/docs/en/cloud-environments#add-a-secret)]
* Clarified shared environments, including how to let their sessions use an API key. [[line 228](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/cloud-environments.md?plain=1#L228)] [[Source](https://code.claude.com/docs/en/cloud-environments#organization-shared-environments)]

#### [desktop-ios-simulator](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/desktop-ios-simulator.md) [[Source](https://code.claude.com/docs/en/desktop-ios-simulator)]

* Requires macOS 15 or later. [[line 32](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/desktop-ios-simulator.md?plain=1#L32)] [[Source](https://code.claude.com/docs/en/desktop-ios-simulator#requirements)]
* Explained why simulator tools can be off by organization policy (required sandbox, `allowedWorkspaceFolders`, `requireCoworkFullVmSandbox`). Added a section on keeping them on with a required sandbox via `allowMobileSimulatorToolsOutsideSandbox`. [[lines 170-218](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/desktop-ios-simulator.md?plain=1#L170-L218)] [[Source](https://code.claude.com/docs/en/desktop-ios-simulator#turn-off-simulator-access)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* New variables: `CLAUDE_CODE_ATTRIBUTION_PROJECT`, `CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK`, `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS`, `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS` and `CLAUDE_CODE_MCP_TOOL_DISCOVERY`. [[line 223](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/env-vars.md?plain=1#L223)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Added entries for "Sign in again" prompts in the Code tab and the "Switched to <fallback> because <model> is not available" notice. [[line 261](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/errors.md?plain=1#L261)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* Documented "Couldn't send feedback" failures and organization-disabled feedback. [[line 2654](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/errors.md?plain=1#L2654)] [[Source](https://code.claude.com/docs/en/errors#couldnt-send-feedback)]

#### [hipaa-setup](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/hipaa-setup.md) [[Source](https://code.claude.com/docs/en/hipaa-setup)]

* New section on restricting what Claude Code can reach from a developer's computer (shell commands, hooks, local MCP servers, mods) using managed settings. [[line 340](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/hipaa-setup.md?plain=1#L340)] [[Source](https://code.claude.com/docs/en/hipaa-setup#restrict-what-claude-code-can-reach-from-a-developers-computer)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* `cloud_credential_error` now also covers Azure credentials (v2.1.317 or later). [[line 343](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/hooks.md?plain=1#L343)] [[Source](https://code.claude.com/docs/en/hooks#matcher-patterns)]
* Added an "Environment variables a hook inherits" section. [[line 825](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/hooks.md?plain=1#L825)] [[Source](https://code.claude.com/docs/en/hooks#environment-variables-a-hook-inherits)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* Automatic model fallback now switches to a backup model on overload, unavailability or non-retryable server errors. Auth, rate-limit, request-size, transport and policy denials don't trigger it. [[line 573](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/model-config.md?plain=1#L573)] [[Source](https://code.claude.com/docs/en/model-config#fallback-model-chains)]
* New "When a model is not available to your account" section, with the `CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1` opt-out. [[line 607](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/model-config.md?plain=1#L607)] [[Source](https://code.claude.com/docs/en/model-config#when-a-model-is-not-available-to-your-account)]

#### [network-config](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/network-config.md) [[Source](https://code.claude.com/docs/en/network-config)]

* Network variables can also be set in `settings.json`, with limits in cloud and Desktop sessions. [[line 25](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/network-config.md?plain=1#L25)] [[Source](https://code.claude.com/docs/en/network-config#enterprise-network-configuration)]
* New section on setting a proxy or `NO_PROXY` for Claude Desktop local sessions through managed settings. [[lines 70-105](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/network-config.md?plain=1#L70-L105)] [[Source](https://code.claude.com/docs/en/network-config#basic-authentication)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* A Bash command the shell parser can't trace (for example multiple `cd`s or a subshell) always prompts, even in bypass mode. [[line 55](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/permission-modes.md?plain=1#L55)] [[Source](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves)]
* Updated auto mode requirements: all providers, Opus 4.6+, Sonnet 4.6+, Haiku 5.5 or Fable models. Added minimum versions on cloud providers. [[lines 379-395](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/permission-modes.md?plain=1#L379-L395)] [[Source](https://code.claude.com/docs/en/permission-modes#eliminate-permission-prompts-with-auto-mode)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* New keys: `allowMobileSimulatorToolsOutsideSandbox` and `disableRemoteControl`. [[line 42](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/settings-reference.md?plain=1#L42)] [[Source](https://code.claude.com/docs/en/settings-reference#settings-index)]
* `feedbackDrafts` was removed on December 7, 2026, along with Claude-drafted feedback. [[line 128](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/settings-reference.md?plain=1#L128)] [[Source](https://code.claude.com/docs/en/settings-reference#settings-index)]
* Described fallback model behavior for the model setting. [[line 454](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/settings-reference.md?plain=1#L454)] [[Source](https://code.claude.com/docs/en/settings-reference#fallbackmodel)]

#### [tools-reference](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/tools-reference.md) [[Source](https://code.claude.com/docs/en/tools-reference)]

* Added the `Artifact` tool, which publishes an HTML file to claude.ai as an artifact. [[line 30](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/tools-reference.md?plain=1#L30)] [[Source](https://code.claude.com/docs/en/tools-reference#tools-reference)]
* The `SendFeedback` tool was removed on December 7, 2026. [[line 64](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/tools-reference.md?plain=1#L64)] [[Source](https://code.claude.com/docs/en/tools-reference#tools-reference)]
* Foreground commands that hit their timeout can be moved to the background. `BASH_MAX_OUTPUT_LENGTH` is documented up to 150,000 characters. [[line 194](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/tools-reference.md?plain=1#L194)] [[Source](https://code.claude.com/docs/en/tools-reference#output-limits)]
* EnterWorktree asks for approval for paths outside `.claude/worktrees/`. [[line 327](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/tools-reference.md?plain=1#L327)] [[Source](https://code.claude.com/docs/en/tools-reference#enterworktree-tool-behavior)]
* Read has a token limit that can be overridden, and from v2.1.296 `allow_large: true` reads a large file in one call. [[line 575](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/claude-code/tools-reference.md?plain=1#L575)] [[Source](https://code.claude.com/docs/en/tools-reference#large-files)]

-----

## API changes

### New Documents

#### [manage-claude/claude-tag-bundle-plugins](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/claude-tag-bundle-plugins.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-plugins)]

How to find plugin IDs, then read and replace the plugins a Claude Tag Bundle loads. It covers required scopes (`read:claude_tag`, `write:claude_tag`, `read:plugins`) and has multi-language samples.

#### [manage-claude/claude-tag-bundle-repositories](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/claude-tag-bundle-repositories.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-repositories)]

How to read and replace the GitHub repositories a Bundle can write to (`repositories`) or only read (`read_only_repositories`). It lists the prerequisites, including a connected GitHub organization.

#### [manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags.md) [[Source](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/chat-and-session-tags)]

Beta reports of Enterprise usage and cost by tag (such as a cost code) across projects, chats and Claude Code/Cowork sessions. Usage outside a project counts toward the tag on its chat or session.

#### [managed-agents/self-hosted/dynamic-workflows](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/managed-agents/self-hosted/dynamic-workflows.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/dynamic-workflows)]

Where workflow scripts run on a self-hosted server, how to limit a run's spend, end a run, or turn dynamic workflows off. They are on by default (beta).

#### [managed-agents/self-hosted/files](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/managed-agents/self-hosted/files.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/files)]

Files API (preview) for self-hosted servers. It needs a file store (bucket or directory). Clients can upload, list, read metadata and delete files, but can't download uploads. Files can be used in `image` and `document` blocks.

#### [managed-agents/self-hosted/kubernetes/runc](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/managed-agents/self-hosted/kubernetes/runc.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/kubernetes/runc)]

Running sandboxes under `runc` on Kubernetes nodes that can't run gVisor or Kata. It warns that agents share the node's kernel, so the nodes should be dedicated and outside GKE.

#### [managed-agents/self-hosted/scheduled-deployments](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/managed-agents/self-hosted/scheduled-deployments.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/scheduled-deployments)]

Checking that scheduled runs start, whose access they use, and stopping the runs of someone who leaves. Each run starts a new session and keeps its volume (10 GiB by default). They aren't available with a custom authorization service.

### Changed documents

#### [manage-claude/claude-tag-api](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/claude-tag-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api)]

* Grew from 14 endpoints across four resources to 19 across six, adding Bundles (list, read, change instructions), Bundle repositories and Bundle plugins. [[lines 23-34](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/claude-tag-api.md?plain=1#L23-L34)] [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api#endpoints)]
* Listed tasks that stay in claude.ai: creating or deleting a bundle, renaming it, and managing spend limits. [[lines 36-42](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/claude-tag-api.md?plain=1#L36-L42)] [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api#endpoints)]

#### [manage-claude/compliance-sessions](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/compliance-sessions.md) [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-sessions)]

* Session responses now include a `tags` object. Users can tag local sessions outside projects (beta). [[line 110](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/compliance-sessions.md?plain=1#L110)] [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-sessions#sessions-on-users-machines-local-sessions)]
* Clarified that Claude Code cloud sessions are covered. [[line 47](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/compliance-sessions.md?plain=1#L47)] [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-sessions#endpoint-families-and-coverage)]

#### [managed-agents/self-hosted/kubernetes](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/managed-agents/self-hosted/kubernetes.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/kubernetes)]

* Expanded with about 40 lines on runtime options, linking the new `runc` page.

#### [managed-agents/self-hosted/restore-a-backup](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/managed-agents/self-hosted/restore-a-backup.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/restore-a-backup)]

* Added restore guidance (about 30 lines).

#### [managed-agents/self-hosted/roll-back](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/managed-agents/self-hosted/roll-back.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/roll-back)]

* Added about 26 lines of rollback guidance.

#### [managed-agents/self-hosted/upgrade](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/managed-agents/self-hosted/upgrade.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/upgrade)]

* Added about 70 lines of upgrade steps. The special cases page was also expanded (`upgrade/special-cases`).

#### [manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits](https://github.com/gpambrozio/ClaudeDocs/blob/79fad161827e6e0440add7a0ff7f6f3ca8f7ffc3/docs-md/api/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits.md) [[Source](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags/rules-and-limits)]

* Updated rules and limits for chat and session tags. The troubleshooting page gained about 19 lines.
