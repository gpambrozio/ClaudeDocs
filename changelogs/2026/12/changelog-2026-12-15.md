# [Claude docs changes for December 15th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/6464dcce78ef06c7bf661dfe106fa65e2f48fffd) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/6464dcce78ef06c7bf661dfe106fa65e2f48fffd)]

## Executive Summary
- Claude Code 2.1.347 adds `/eval-builder`, company sign-in to LLM gateways through `inferenceIdpOidc`, a safeguard against `rm` on your home folder or system folders, and several breaking changes (`CLAUDE_CONFIG_DIR`, TLS certificates, `xargs` Bash rules).
- The Plugins API is out of beta. It has about 25 new endpoint reference pages for plugins, plugin marketplaces, versions, shares and installation settings, plus a troubleshooting guide.
- The Usage and Cost Analytics API can now break down usage and cost by claude.ai project and project tag (beta).
- The HIPAA setup guide now covers the unified HIPAA configuration, including cloud sessions, scheduled tasks and Remote Control.
- PR Steward can now work on pull requests opened by bots such as Renovate and Dependabot. The docs include trust and security guidance.

## New Claude Code versions

### [2.1.347](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/versions/2.1.347.md)

#### New features

* Added `/eval-builder` (beta on paid plans) to test `/code-review` on your past pull requests and see whether a `REVIEW.md` change helps
* Added a prompt to allow an action that auto mode blocked (`ctrl+x y` to always allow, `ctrl+x o` to allow once)
* Added a safeguard on macOS, Linux and WSL that refuses `rm` on your home folder, the whole disk or a top-level system folder
* Added `/desktop` and `claude --desktop` for API key and Console users
* Added company sign-in through your identity provider with `inferenceIdpOidc` and `ANTHROPIC_BASE_URL` in managed settings, with no `apiKeyHelper` script needed
* Added skills from MCP servers (beta) on Bedrock, Vertex and Foundry when an admin sets `disableDirectMcpSkills` to `false`
* Added MCP tasks (long-running tool calls) in forks, in subagents in VS Code and Claude Desktop, and on cloud providers. `CLAUDE_CODE_DISABLE_MCP_TASKS=1` turns them off
* Added a warning in the last 7 days before an Enterprise Admin Console sign-in expires
* Added OpenTelemetry export retries over HTTP, and support for IPv6 addresses and `user:password@` in endpoints
* Added title search to the Artifact tool
* Self-hosted runner: added secret rotation without a restart, low-memory metrics, and `connected` and `last_error` in `/healthz`
* VS Code: added a "Show older messages" button, the `claudeCode.transcriptWidth` setting, session deletion, and the minutes left on the prompt cache
* Claude Code on the web: added an Owner setting to turn off personal cloud environments, and a "Download all" button

#### Existing feature improvements

* `/effort` and `ultrathink` on Bedrock, Google Cloud and the Claude apps gateway keep the prompt cache. `ultrathink` runs at xhigh
* Improved PDF reading and file search on cloud providers, and compaction on cloud providers now tells Claude which skills were cut
* Improved mouse use in fullscreen mode and screen reader support
* Plan mode asks more questions before planning when your request is unclear
* `/remote-control <message>` now turns Remote Control on and sends the message. Use `/rename` to name the session. `/remote-control off` turns it off
* `/code-review` with no target now reviews only the current branch of a Graphite or git-town stack. Security and `REVIEW.md` findings are labeled, and "Important" is gone
* `/logout` asks MCP servers to revoke recent logins
* **Breaking:** when `CLAUDE_CONFIG_DIR` is set, `~/.claude` instructions stop loading
* **Breaking:** TLS now refuses trusted certificates that aren't marked as a certificate authority or are limited to another use
* **Breaking:** Bash allow rules such as `Bash(rm *)` no longer cover commands run through `xargs`
* **Breaking:** in Agent SDK apps and GitHub Actions, read-only Bash commands with shell syntax now need permission or an allow rule
* **Breaking:** `$N` in skills and commands is now one digit. Use `$ARGUMENTS[10]` for later arguments
* **Breaking:** self-hosted runner sessions with `--nested-model-access` and server-managed settings refuse an older Claude Code
* After an unexplained 400 error behind gateways or on cloud providers, Claude Code retries once and then turns off optional API features until `/clear`

#### Major bug fixes

* Fixed Claude being told to carry on without asking after `/compact`
* Fixed auto mode ignoring what you say to subagents and your declined prompts
* Fixed `WebFetch` allow rules not covering pages read through a subagent
* Fixed Re-authenticate in `/mcp` signing you out of some servers, and MCP tools missing when an HTTP server's first tool list is cut off
* Fixed Claude overwriting saved memories and `MEMORY.md` lines it hadn't read, and deleting the wrong cells in Jupyter notebooks without cell IDs
* Fixed `SessionStart` hooks that append to `CLAUDE_ENV_FILE` duplicating lines on every resume and compaction
* Fixed `/rewind` leaving agents running, and Esc during `/ultrareview` claiming it was cancelled while it still ran and could bill you
* Fixed subagents being unable to write `.md` files whose names start with report, summary, findings or analysis
* Fixed turns failing behind gateways that drop or rewrite effort settings and behind LiteLLM fallbacks
* Fixed a macOS slowdown with sandboxed commands on network drives and a Linux startup crash under restrictive seccomp profiles

-----

## Claude Code changes

### New Documents

None.

### Changed documents

#### [admin-setup](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/admin-setup.md) [[Source](https://code.claude.com/docs/en/admin-setup)]

* Minor updates to cross-references and wording.

#### [agent-teams](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/agent-teams.md) [[Source](https://code.claude.com/docs/en/agent-teams)]

* With split panes and `/tags`, use tmux (including `tmux -CC` in iTerm2). Teammate usage in iTerm2 panes without tmux isn't tagged. [[line 114](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/agent-teams.md?plain=1#L114)] [[Source](https://code.claude.com/docs/en/agent-teams#choose-a-display-mode)]

#### [artifacts](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/artifacts.md) [[Source](https://code.claude.com/docs/en/artifacts)]

* Depending on the permission mode, a new artifact published in response to your prompt can skip the permission prompt. [[line 71](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/artifacts.md?plain=1#L71)] [[Source](https://code.claude.com/docs/en/artifacts#when-claude-code-asks-before-publishing)]
* A new five-step guide covers syncing `/design-sync` to a design system that moved from standalone Claude Design, which has closed. [[lines 386-420](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/artifacts.md?plain=1#L386-L420)] [[Source](https://code.claude.com/docs/en/artifacts#sync-to-a-design-system-that-moved-from-standalone-claude-design)]

#### [cloud-environments](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/cloud-environments.md) [[Source](https://code.claude.com/docs/en/cloud-environments)]

* With the unified HIPAA configuration applied, an Owner must allow a host before secrets attach to requests. Network access follows a dedicated HIPAA section. [[line 157](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/cloud-environments.md?plain=1#L157)] [[Source](https://code.claude.com/docs/en/cloud-environments#which-requests-get-the-secret)]
* Clarified default network access levels and which Anthropic API calls stay reachable or blocked. [[lines 236-274](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/cloud-environments.md?plain=1#L236-L274)] [[Source](https://code.claude.com/docs/en/cloud-environments#network-access)]

#### [code-review-local](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/code-review-local.md) [[Source](https://code.claude.com/docs/en/code-review-local)]

* A new table defines finding severities (Important, Pre-existing, Nit). [[lines 90-102](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/code-review-local.md?plain=1#L90-L102)] [[Source](https://code.claude.com/docs/en/code-review-local#how-findings-are-reported)]
* A new section explains how to show nits and pre-existing bugs, which are hidden by default below `max` effort. [[lines 100-102](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/code-review-local.md?plain=1#L100-L102)] [[Source](https://code.claude.com/docs/en/code-review-local#show-nits-and-pre-existing-bugs)]

#### [commands](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/commands.md) [[Source](https://code.claude.com/docs/en/commands)]

* Added `/tags` to choose up to five admin-defined usage tags for a session. [[line 170](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/commands.md?plain=1#L170)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]
* Added `/design consent`, `/design revoke` and `/design-login`, and updated `/design-sync` now that standalone Claude Design is closed. [[lines 93-95](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/commands.md?plain=1#L93-L95)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Added the `403` "Access restricted by network policy" error for cloud sessions and scheduled tasks. [[line 210](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/errors.md?plain=1#L210)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* Added pointers to the HIPAA configuration guidance for network and cloud session errors. [[lines 2464-2466](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/errors.md?plain=1#L2464-L2466)] [[Source](https://code.claude.com/docs/en/errors#host-not-allowed-in-a-cloud-session)]

#### [hipaa-setup](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/hipaa-setup.md) [[Source](https://code.claude.com/docs/en/hipaa-setup)]

* Rewritten around the unified HIPAA configuration, which also covers cloud sessions, scheduled tasks and Remote Control once enabled. It is distinguished from the earlier local-mode configuration. [[lines 17-43](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/hipaa-setup.md?plain=1#L17-L43)] [[Source](https://code.claude.com/docs/en/hipaa-setup#set-up-claude-code-for-a-hipaa-ready-organization)]
* New before/after setup steps: prepare computers, then confirm the configuration with the footer and `/status`. Also adds a section on cloud sessions and Remote Control under the configuration.

#### [llm-gateway-rollout](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/llm-gateway-rollout.md) [[Source](https://code.claude.com/docs/en/llm-gateway-rollout)]

* A new "Set up sign-in with company accounts" section covers OIDC registration with your identity provider using `inferenceIdpOidc`. [[lines 210-275](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/llm-gateway-rollout.md?plain=1#L210-L275)] [[Source](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)]
* Clarified per-developer gateway keys and the authentication variables. [[lines 104-175](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/llm-gateway-rollout.md?plain=1#L104-L175)] [[Source](https://code.claude.com/docs/en/llm-gateway-rollout#issue-developer-credentials)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* Updated MCP skills guidance: availability by plan and login type, auto mode behavior, ask rules, model requirements, and cloud provider and compliance-setting restrictions. [[lines 1978-2039](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/mcp.md?plain=1#L1978-L2039)] [[Source](https://code.claude.com/docs/en/mcp#approvals-for-mcp-skills)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* Explained how Organization settings > Models restrictions interact with `availableModels`, Cowork and the Auto model setting, and listed the limits of the Models page. [[lines 362-370](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/model-config.md?plain=1#L362-L370)] [[Source](https://code.claude.com/docs/en/model-config#when-the-allowlist-limits-cowork)]

#### [plugins/anthropic-marketplaces](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/plugins/anthropic-marketplaces.md) [[Source](https://code.claude.com/docs/en/plugins/anthropic-marketplaces)]

* The `claude-community` marketplace is now deprecated, with guidance on moving off it. The page also describes how Claude Code adds the official marketplace on first start. [[lines 17-43](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/plugins/anthropic-marketplaces.md?plain=1#L17-L43)] [[Source](https://code.claude.com/docs/en/plugins/anthropic-marketplaces#anthropics-marketplaces)]

#### [pr-steward-setup](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/pr-steward-setup.md) [[Source](https://code.claude.com/docs/en/pr-steward-setup)]

* A new section on running PR Steward on pull requests from bots such as `renovate[bot]` and `dependabot[bot]`. It covers which bots to trust, what a session can reach, and auto-merge risks. [[lines 135-250](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/pr-steward-setup.md?plain=1#L135-L250)] [[Source](https://code.claude.com/docs/en/pr-steward-setup#run-pr-steward-on-pull-requests-from-bots)]
* Clarified when the **On** setting starts PR Steward. [[line 123](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/pr-steward-setup.md?plain=1#L123)] [[Source](https://code.claude.com/docs/en/pr-steward-setup#choose-when-pr-steward-starts-in-each-repository)]

#### [pr-steward-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/pr-steward-troubleshooting.md) [[Source](https://code.claude.com/docs/en/pr-steward-troubleshooting)]

* Added a "didn't start on a pull request from a bot" section and skip reasons for forks and authors without write access. [[lines 41-80](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/pr-steward-troubleshooting.md?plain=1#L41-L80)] [[Source](https://code.claude.com/docs/en/pr-steward-troubleshooting#pull-requests-that-pr-steward-doesnt-start-on)]

#### [routines](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/routines.md) [[Source](https://code.claude.com/docs/en/routines)]

* A note says the default network allowlist doesn't apply under the unified HIPAA configuration. [[line 449](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/routines.md?plain=1#L449)] [[Source](https://code.claude.com/docs/en/routines#environments-and-network-access)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* Added the `inferenceIdpOidc` setting for signing in to an LLM gateway with company accounts. [[line 142](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/settings-reference.md?plain=1#L142)] [[Source](https://code.claude.com/docs/en/settings-reference#settings-index)]
* Updated `disableDirectMcpSkills` (`false` on a cloud provider is allowed from v2.1.347) and noted that the skills lock also blocks MCP skills. [[lines 4319-4713](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/settings-reference.md?plain=1#L4319-L4713)] [[Source](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomizationskills)]
* Clarified Linux and WSL2 sandbox requirements and the behavior of the out-of-allowlist host setting. [[lines 1354-2315](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/settings-reference.md?plain=1#L1354-L2315)] [[Source](https://code.claude.com/docs/en/settings-reference#sandboxenabled)]

#### [workflows](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/workflows.md) [[Source](https://code.claude.com/docs/en/workflows)]

* A new "Resume a run" section explains pressing `p` in `/workflows`, which agents run again after a failure, and editing a single run's script. [[lines 346-454](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/claude-code/workflows.md?plain=1#L346-L454)] [[Source](https://code.claude.com/docs/en/workflows#edit-a-saved-script)]

-----

## API changes

### New Documents

#### [api/organization/plugins and plugin_marketplaces reference (about 25 pages)](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/api/organization/plugins.md) [[Source](https://platform.claude.com/docs/en/api/organization/plugins)]

New endpoint reference pages for the Plugins API, now out of beta:

* Plugins: create, list, retrieve, update, delete.
* Versions: create, list, retrieve, download.
* Shares: list.
* Installation settings: list, update, remove. A beta update endpoint was also added.
* Plugin marketplaces: list, retrieve, update, `validate_archive`, `validate_repository`.

#### [api/organization/api_keys/delete](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/api/organization/api_keys/delete.md) [[Source](https://platform.claude.com/docs/en/api/organization/api_keys/delete)]

A new reference page for deleting an organization API key, with a beta variant at `api/beta/organization/api_keys/delete`.

#### [manage-claude/plugins-api/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/manage-claude/plugins-api/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/manage-claude/plugins-api/troubleshooting)]

A guide to troubleshooting the Plugins API. It covers content scans that block a plugin version, scans that end `errored`, and failed uploads, including how to tell whether an upload was stored.

#### [manage-claude/usage-cost-analytics-api/projects-and-project-tags](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/manage-claude/usage-cost-analytics-api/projects-and-project-tags.md) [[Source](https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api/projects-and-project-tags)]

A beta guide to reporting Claude Enterprise usage and cost by claude.ai project or project tag, for example spend per department or cost code. It has two companion pages, `projects-and-project-tags/rules-and-limits` and `projects-and-project-tags/troubleshooting`.

### Changed documents

#### [release-notes/overview](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/release-notes/overview.md) [[Source](https://platform.claude.com/docs/en/release-notes/overview)]

* December 14: the Plugins API is out of beta and no longer needs the `ce-plugins-2026-09-01` header. It requires a valid `anthropic-version` header, and `content_scan.reason` values now use underscores instead of hyphens. [[lines 1-5](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/release-notes/overview.md?plain=1#L1-L5)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#overview)]
* Usage and Cost Analytics API now supports breakdowns by claude.ai project and project tag (beta). [[line 27](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/release-notes/overview.md?plain=1#L27)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#december-10-2026)]

#### [managed-agents/self-hosted/configure](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/managed-agents/self-hosted/configure.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/configure)]

* Configuration details for self-hosted sandboxes were updated.

#### [test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks](https://github.com/gpambrozio/ClaudeDocs/blob/6464dcce78ef06c7bf661dfe106fa65e2f48fffd/docs-md/api/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks.md) [[Source](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)]

* Revised the guidance on mitigating jailbreaks.
