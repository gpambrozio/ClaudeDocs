# [Claude docs changes for December 8th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/bf29f493e6025cc76d3fd36793ee6cf13e10ceec) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/bf29f493e6025cc76d3fd36793ee6cf13e10ceec)]

## Executive Summary
- Claude Code 2.1.340 adds `lockedEffortLevel` for admins and Google sign-in for Vertex AI organizations. It also changes permission behavior: accept edits mode now asks before every `mv`, and auto mode blocks flagged browser and simulator MCP actions.
- Claude Managed Agents gets workload authorization grants (beta). An agent can call an OAuth-protected MCP server as itself, with no secret for you to store. Two new guides cover the feature.
- Centralized Management is out of beta, with Admin API keys that work across all organizations under a parent organization. The Compliance API Activity Feed also copies sign-in and security-setting activities to each linked organization.
- Claude Code docs add Desktop-managed MCP list scoping (`desktopMcpServersListScope`), `/plugin install` from a git address, and mobile "start a session from a link" URLs.
- The Agent SDK adds `askWhenAutoModeCannotCheck` and `decisionClassification` for permission callbacks.

## New Claude Code versions

### [2.1.340](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/versions/2.1.340.md)

#### New features

* Added `lockedEffortLevel` to managed settings so admins can lock the effort level for their organization
* Added Google sign-in in `/login` for Vertex AI organizations managed in the Enterprise Admin Console
* Added warnings when an organization-configured plugin can't be installed, and when `claude -p` can't save its transcript
* Gateway: added `managed.require_loaded_settings`, sign-ins plus request IP address and user agent in audit events, and startup warnings for four settings Claude Desktop stops accepting on December 17, 2026
* Claude Tag: added a Compliance API record when Claude is first added to or used in a Slack channel (Enterprise plans)
* Claude Code on the web: live output for more commands in some cloud sessions

#### Existing feature improvements

* Computer use on macOS 15 or later now works in the background, so you can keep using your Mac (change it under "How Claude uses the apps you allow" in `/config`)
* Faster diffs for small edits in very large files
* Windows: about a quarter less memory per session, and faster hook startup on Bedrock, Vertex and Foundry
* Cloud scheduled tasks search for a page if nobody answers a request to open a web page
* Accept edits mode now asks before every `mv`. Headless, background and scheduled runs in that mode need an allow rule such as `Bash(mv *)`
* Auto mode blocks browser and simulator actions from MCP servers, such as Playwright clicks, when its safety check flags them, even if a rule allows them
* Team or Enterprise logins that expire now usually stop Claude Code instead of continuing on a saved Console sign-in
* Remote Control stops when the computer signs in to a different account
* Skills, commands and agents with frontmatter over 64 KB no longer load (`/status` names the file)
* Windows: Bash commands now treat backslashes the way Git Bash does
* Self-hosted runner (breaking): sessions use the cloud provider and sign-in command in `managed-settings.json`, billed to your cloud account
* VS Code: lower memory use, faster first start on macOS 14+, and a start screen showing which recent session needs your input

#### Major bug fixes

* Fixed crashes in Intel Linux containers on Apple silicon Macs, with an invalid `~/.claude.json`, and when `NODE_OPTIONS` has `--inspect`
* Fixed messages missing from a resumed conversation after Claude Code was killed mid-response
* Fixed hangs when git doesn't respond
* Fixed pasted text lost on a double paste
* Fixed MCP tools staying unavailable after a slow remote reply
* Fixed auto mode refusing many actions that a hook had changed
* Fixed artifacts that couldn't be published after `/clear`, a rewind or a fork
* Fixed a killed `grep` or `diff` being reported as "No matches found" or "Files differ"
* Fixed some plugins being turned off by an update (regression in 2.1.339)
* Fixed `claude respawn --all` repeating shell commands that had already run
* Fixed a mistyped `maxEffortLevel` or `forceLoginMethod` in managed settings being silently ignored
* Remote Control: fixed messages being lost when Claude Code closed before reading them

-----

## Claude Code changes

### Changed documents

#### [agent-sdk/claude-code-features](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/agent-sdk/claude-code-features.md) [[Source](https://code.claude.com/docs/en/agent-sdk/claude-code-features)]

* Clarified that project and local sources load CLAUDE.md, rules and CLAUDE.local.md from parent directories. [[lines 70-106](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/agent-sdk/claude-code-features.md?plain=1#L70-L106)] [[Source](https://code.claude.com/docs/en/agent-sdk/claude-code-features#control-filesystem-settings-with-settingsources)]

#### [agent-sdk/typescript](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/agent-sdk/typescript.md) [[Source](https://code.claude.com/docs/en/agent-sdk/typescript)]

* New `askWhenAutoModeCannotCheck` option sends tool calls to `canUseTool` when auto mode's safety check doesn't run; the callback gets `autoModeUnchecked: true`. [[line 547](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L547)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#options)]
* New `decisionClassification` field on `PermissionResult` (`user_temporary`, `user_permanent`, `user_reject`, `config`) sets the `source` reported by the `tool_decision` event. [[lines 1452-1469](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L1452-L1469)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#permissionresult)]
* New fields: `toolsUsed` on agent output, `lastViewedAt` on artifact output, and `subagent_type`, `workflow_name` and `prompt` on task-started messages. [[line 4198](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L4198)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#agent)]

#### [approvals-setup](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/approvals-setup.md) [[Source](https://code.claude.com/docs/en/approvals-setup)]

* Explains that naming `claude/code_review` in a policy can trigger billed Code Reviews, and lists ways to stop those runs. [[lines 142-149](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/approvals-setup.md?plain=1#L142-L149)] [[Source](https://code.claude.com/docs/en/approvals-setup#control-what-approvals-spends)]

#### [artifacts](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/artifacts.md) [[Source](https://code.claude.com/docs/en/artifacts)]

* Artifacts can load Google Fonts and scripts from six public CDN hosts. Other external requests are still blocked by the CSP. [[lines 320-412](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/artifacts.md?plain=1#L320-L412)] [[Source](https://code.claude.com/docs/en/artifacts#improve-the-visual-design)]

#### [best-practices](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/best-practices.md) [[Source](https://code.claude.com/docs/en/best-practices)]

* Mentions `/code-review` as a fresh-subagent review, and adds a caution that auto mode is a classifier that can be wrong, so "never" rules belong in deny rules or hooks. [[line 246](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/best-practices.md?plain=1#L246)] [[Source](https://code.claude.com/docs/en/best-practices#give-claude-a-check-to-run)]
* Notes that `--allowedTools` combined with `--permission-mode dontAsk` refuses other prompting calls in scripts. [[line 544](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/best-practices.md?plain=1#L544)] [[Source](https://code.claude.com/docs/en/best-practices#run-claude-from-a-script)]

#### [claude-directory](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/claude-directory.md) [[Source](https://code.claude.com/docs/en/claude-directory)]

* New "Directory locations" section covering project versus `~/.claude`, and `CLAUDE_CONFIG_DIR`. [[lines 210-218](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/claude-directory.md?plain=1#L210-L218)] [[Source](https://code.claude.com/docs/en/claude-directory#directory-locations)]
* Scratchpad now documents per-platform temp paths, `CLAUDE_CODE_TMPDIR`, and the `scratchpad_dir` hook field. [[lines 359-367](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/claude-directory.md?plain=1#L359-L367)] [[Source](https://code.claude.com/docs/en/claude-directory#session-scratchpad-directory)]
* Added `child-logs/`, `session-env/`, and other cleanup entries, and the `claude purge` confirmation prompt. [[lines 316-318](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/claude-directory.md?plain=1#L316-L318)] [[Source](https://code.claude.com/docs/en/claude-directory#cleaned-up-automatically)]

#### [common-workflows](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/common-workflows.md) [[Source](https://code.claude.com/docs/en/common-workflows)]

* Added a "Plan before editing" entry and a note that Claude Code works in any directory of markdown files, such as a notes vault. [[lines 12-276](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/common-workflows.md?plain=1#L12-L276)] [[Source](https://code.claude.com/docs/en/common-workflows#common-workflows)]

#### [context-window](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/context-window.md) [[Source](https://code.claude.com/docs/en/context-window)]

* In fullscreen mode, `/context all` shows the per-file list. [[line 99](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/context-window.md?plain=1#L99)] [[Source](https://code.claude.com/docs/en/context-window#check-your-own-session)]

#### [deep-links](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/deep-links.md) [[Source](https://code.claude.com/docs/en/deep-links)]

* New section pointing to mobile session links. [[line 170](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/deep-links.md?plain=1#L170)] [[Source](https://code.claude.com/docs/en/deep-links#open-a-session-in-the-claude-mobile-app)]

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* New managed setting `desktopMcpServersListScope`. [[line 2326](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/desktop.md?plain=1#L2326)] [[Source](https://code.claude.com/docs/en/desktop#managed-settings)]
* Notes that artifacts can load fonts and libraries from third-party hosts. [[line 2525](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/desktop.md?plain=1#L2525)] [[Source](https://code.claude.com/docs/en/desktop#network-access-requirements)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* New `CLAUDE_CODE_WEBFETCH_SILENCE_MS` (WebFetch no-data timeout) and `IS_DEMO` (hides email and organization name). [[lines 448-500](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/env-vars.md?plain=1#L448-L500)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* New entries for "Trusted devices now required" and the WebFetch "No data for <n>s" error. [[lines 96-491](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/errors.md?plain=1#L96-L491)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]

#### [features-overview](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/features-overview.md) [[Source](https://code.claude.com/docs/en/features-overview)]

* Rewrote the precedence section: CLAUDE.md and hooks all apply, while same-name skills, subagents and MCP servers resolve to one, with organization-managed ones winning. [[lines 189-198](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/features-overview.md?plain=1#L189-L198)] [[Source](https://code.claude.com/docs/en/features-overview#precedence-among-personal-project-and-organization-features)]

#### [how-claude-code-works](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/how-claude-code-works.md) [[Source](https://code.claude.com/docs/en/how-claude-code-works)]

* Clarified execution environment versus interface, added Plan to the permission modes list, and linked to model configuration. [[lines 23-163](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/how-claude-code-works.md?plain=1#L23-L163)] [[Source](https://code.claude.com/docs/en/how-claude-code-works#models)]

#### [keybindings](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/keybindings.md) [[Source](https://code.claude.com/docs/en/keybindings)]

* New `PermissionPrompt` context and `permissionPrompt:reportUnwanted` action (Ctrl+X R, Ctrl+X Ctrl+R) for reporting unwanted permission prompts, plus unbind instructions. [[lines 51-189](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/keybindings.md?plain=1#L51-L189)] [[Source](https://code.claude.com/docs/en/keybindings#contexts)]

#### [llm-gateway-protocol](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/llm-gateway-protocol.md) [[Source](https://code.claude.com/docs/en/llm-gateway-protocol)]

* Documents auto mode's server-side classifier review: the `anthropic-beta` value and `safeguards` body field that gateways must pass through, and how `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` interacts with it. [[lines 223-325](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/llm-gateway-protocol.md?plain=1#L223-L325)] [[Source](https://code.claude.com/docs/en/llm-gateway-protocol#beta-header-and-body-field-pairs)]

#### [managed-mcp](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/managed-mcp.md) [[Source](https://code.claude.com/docs/en/managed-mcp)]

* New section on how managed allow/deny lists apply to servers users add to Claude Desktop, controlled by `desktopMcpServersListScope`. [[lines 516-528](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/managed-mcp.md?plain=1#L516-L528)] [[Source](https://code.claude.com/docs/en/managed-mcp#how-managed-lists-apply-to-servers-users-add-to-claude-desktop)]
* Clarified what an empty `managed-mcp.json` blocks and which in-process servers still load. [[lines 47-140](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/managed-mcp.md?plain=1#L47-L140)] [[Source](https://code.claude.com/docs/en/managed-mcp#exclusive-control-with-managed-mcpjson)]

#### [managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/managed-settings.md) [[Source](https://code.claude.com/docs/en/managed-settings)]

* Added the `pluginTrustMessage` setting to the table. [[line 450](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/managed-settings.md?plain=1#L450)] [[Source](https://code.claude.com/docs/en/managed-settings#keys-only-a-managed-source-can-set)]

#### [memory](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/memory.md) [[Source](https://code.claude.com/docs/en/memory)]

* Imports skip code spans and fenced code blocks, so wrapping a path in backticks keeps it literal. [[line 110](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/memory.md?plain=1#L110)] [[Source](https://code.claude.com/docs/en/memory#import-additional-files)]
* Worked example of which CLAUDE.md files load at launch versus on demand, with a diagram; clarified ordering and the filesystem root being skipped. [[lines 140-156](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/memory.md?plain=1#L140-L156)] [[Source](https://code.claude.com/docs/en/memory#how-claudemd-files-load)]
* `.claude/rules/` supports symlinks. [[line 264](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/memory.md?plain=1#L264)] [[Source](https://code.claude.com/docs/en/memory#share-rules-across-projects-with-symlinks)]
* Clarified when `AGENTS.md` is read instead of `CLAUDE.md`. [[lines 378-383](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/memory.md?plain=1#L378-L383)] [[Source](https://code.claude.com/docs/en/memory#when-claude-code-reads-agentsmd)]

#### [mobile](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/mobile.md) [[Source](https://code.claude.com/docs/en/mobile)]

* New "Start a session from a link" section: `claude.ai/code/new` URL parameters `q`/`prompt`, `repo`, `branch`, `mode` and `model`, and when the app ignores `model`. [[lines 69-98](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/mobile.md?plain=1#L69-L98)] [[Source](https://code.claude.com/docs/en/mobile#start-a-session-from-a-link)]

#### [monitoring-usage](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/monitoring-usage.md) [[Source](https://code.claude.com/docs/en/monitoring-usage)]

* The `tool_decision` event source can now be `config` when an SDK callback sets `decisionClassification: "config"`. [[line 1062](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/monitoring-usage.md?plain=1#L1062)] [[Source](https://code.claude.com/docs/en/monitoring-usage#tool-decision-event)]

#### [network-config](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/network-config.md) [[Source](https://code.claude.com/docs/en/network-config)]

* Lists the six CDN hosts artifacts may load libraries from, and warns that a blocked library has no fallback. [[lines 288-297](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/network-config.md?plain=1#L288-L297)] [[Source](https://code.claude.com/docs/en/network-config#third-party-hosts-for-artifact-fonts-and-libraries)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* New "Reads outside the working directories" section: auto mode reads such files without a prompt by default. [[line 530](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/permission-modes.md?plain=1#L530)] [[Source](https://code.claude.com/docs/en/permission-modes#reads-outside-the-working-directories)]

#### [permissions](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/permissions.md) [[Source](https://code.claude.com/docs/en/permissions)]

* Documents `permissions.blockReadsOutsideWorkingDirectories`, which makes file tools refuse reads outside the working directories. [[line 714](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/permissions.md?plain=1#L714)] [[Source](https://code.claude.com/docs/en/permissions#block-file-tool-reads-and-writes-outside-the-working-directories)]

#### [plugins/cli-reference](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/cli-reference.md) [[Source](https://code.claude.com/docs/en/plugins/cli-reference)]

* New `/plugin help` (v2.1.337+), `/plugin install <git address>`, and an `errors` field in JSON output. [[lines 338-886](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/cli-reference.md?plain=1#L338-L886)] [[Source](https://code.claude.com/docs/en/plugins/cli-reference#json-output)]

#### [plugins/install](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/install.md) [[Source](https://code.claude.com/docs/en/plugins/install)]

* New "Install from a git address" section: `/plugin install owner/repo` installs at user scope. [[lines 233-244](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/install.md?plain=1#L233-L244)] [[Source](https://code.claude.com/docs/en/plugins/install#install-from-a-git-address)]
* The install summary now says whether the plugin is usable yet, and a "Configure options" action was added. [[lines 66-290](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/install.md?plain=1#L66-L290)] [[Source](https://code.claude.com/docs/en/plugins/install#install-a-plugin)]

#### [plugins/org](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/org.md) [[Source](https://code.claude.com/docs/en/plugins/org)]

* New `pluginTrustMessage` policy key appends custom text to the trust warning. [[line 190](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/org.md?plain=1#L190)] [[Source](https://code.claude.com/docs/en/plugins/org#control-matrix)]

#### [plugins/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/troubleshooting.md) [[Source](https://code.claude.com/docs/en/plugins/troubleshooting)]

* "Marketplace not found" now covers git-address installs, and the VS Code form for required `userConfig` options. [[lines 123-1048](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/plugins/troubleshooting.md?plain=1#L123-L1048)] [[Source](https://code.claude.com/docs/en/plugins/troubleshooting#marketplace-name-not-found)]

#### [remote-control](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/remote-control.md) [[Source](https://code.claude.com/docs/en/remote-control)]

* Detailed how `remoteControlAtStartup` behaves by settings source (user, managed, server-managed, project/local) and how `off` and `default` choices work. [[lines 202-217](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/remote-control.md?plain=1#L202-L217)] [[Source](https://code.claude.com/docs/en/remote-control#enable-remote-control-for-all-sessions)]
* New troubleshooting entry "Trusted devices now required". [[line 557](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/remote-control.md?plain=1#L557)] [[Source](https://code.claude.com/docs/en/remote-control#trusted-devices-now-required-run-remote-control-to-start-a-new-session)]

#### [sandboxing](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/sandboxing.md) [[Source](https://code.claude.com/docs/en/sandboxing)]

* Clarified which sandbox settings still apply from a developer's own settings under an admin-required sandbox. [[line 783](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/sandboxing.md?plain=1#L783)] [[Source](https://code.claude.com/docs/en/sandboxing#repository-settings-under-an-admin-required-sandbox)]

#### [settings](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/settings.md) [[Source](https://code.claude.com/docs/en/settings)]

* `disableRemoteControl: true` from any scope is honored even over a managed `false` (v2.1.339+), and `remoteControlAtStartup` project/local rules were clarified. [[lines 323-330](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/settings.md?plain=1#L323-L330)] [[Source](https://code.claude.com/docs/en/settings#exceptions-to-managed-settings-precedence)]
* Added a `/status` tip for finding which managed source applies. [[line 94](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/settings.md?plain=1#L94)] [[Source](https://code.claude.com/docs/en/settings#check-what-your-organization-enforces)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* New `desktopMcpServersListScope` setting (`code`, `all`, `off`) with an example. [[lines 4554-4575](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/settings-reference.md?plain=1#L4554-L4575)] [[Source](https://code.claude.com/docs/en/settings-reference#desktopmcpserverslistscope)]
* `excludedCommands` merging now depends on whether the sandbox is admin-required; repo settings are ignored in that case. [[lines 1415-1419](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/settings-reference.md?plain=1#L1415-L1419)] [[Source](https://code.claude.com/docs/en/settings-reference#sandboxexcludedcommands)]
* `pluginTrustMessage`, `disableRemoteControl` and `remoteControlAtStartup` entries updated. [[lines 4015-5153](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/settings-reference.md?plain=1#L4015-L5153)] [[Source](https://code.claude.com/docs/en/settings-reference#plugintrustmessage)]

#### [vs-code](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/vs-code.md) [[Source](https://code.claude.com/docs/en/vs-code)]

* New prompt cache clock showing time left before the cache expires. [[lines 183-186](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/vs-code.md?plain=1#L183-L186)] [[Source](https://code.claude.com/docs/en/vs-code#use-the-prompt-box)]
* With New Look on (v2.1.334+), `mermaid` blocks render as diagrams. [[line 285](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/vs-code.md?plain=1#L285)] [[Source](https://code.claude.com/docs/en/vs-code#mermaid-diagrams-in-responses)]
* New "Rewind session to here" checkpoint option. [[line 382](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/vs-code.md?plain=1#L382)] [[Source](https://code.claude.com/docs/en/vs-code#rewind-with-checkpoints)]
* New shortcuts: Go to Previous/Next Prompt, Next/Previous Session, and Review Session Changes. [[lines 700-711](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/vs-code.md?plain=1#L700-L711)] [[Source](https://code.claude.com/docs/en/vs-code#vs-code-commands-and-shortcuts)]
* New `respectGitIgnore` setting for @-mention suggestions. [[line 818](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/vs-code.md?plain=1#L818)] [[Source](https://code.claude.com/docs/en/vs-code#extension-settings)]
* Plugin install form for required options, with masked secrets. [[lines 525-527](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/vs-code.md?plain=1#L525-L527)] [[Source](https://code.claude.com/docs/en/vs-code#install-plugins)]
* New troubleshooting for the "managed by your organization and must be completed in the terminal" sign-in message and for rebinding `Claude Code: Focus Input`. [[lines 858-1058](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/claude-code/vs-code.md?plain=1#L858-L1058)] [[Source](https://code.claude.com/docs/en/vs-code#sign-in-to-a-claude-apps-gateway)]

-----

## API changes

### New Documents

#### [managed-agents/accept-workload-authorization-grants](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/managed-agents/accept-workload-authorization-grants.md) [[Source](https://platform.claude.com/docs/en/managed-agents/accept-workload-authorization-grants)]

Guide for MCP server owners on setting up an OAuth authorization server and an MCP server so that Claude Managed Agents can access them through workload authorization grants (beta).

#### [managed-agents/workload-authorization-grants](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/managed-agents/workload-authorization-grants.md) [[Source](https://platform.claude.com/docs/en/managed-agents/workload-authorization-grants)]

New beta feature, part of agent identity, that lets a Managed Agent call an OAuth-protected MCP server as itself, with no secret for you to store. Access is by request.

#### [api/beta/user_profiles/eligibility_lists](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/api/beta/user_profiles/eligibility_lists.md) [[Source](https://platform.claude.com/docs/en/api/beta/user_profiles/eligibility_lists)]

New API reference for user profile eligibility lists, with list, retrieve and download endpoints (`eligibility_lists/list`, `eligibility_lists/retrieve`, `eligibility_lists/download`). Only platforms that Anthropic has approved can call them.

### Changed documents

#### [home](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/home.md) [[Source](https://platform.claude.com/docs/en/home)]

* What's new list updated with the December 8 items: Centralized Management, Compliance activity copies, and workload authorization grants. [[lines 284-287](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/home.md?plain=1#L284-L287)] [[Source](https://platform.claude.com/docs/en/home#whats-new)]

#### [manage-claude/admin-api-keys](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/manage-claude/admin-api-keys.md) [[Source](https://platform.claude.com/docs/en/manage-claude/admin-api-keys)]

* New "Keys under Centralized Management" section. Cross-organization keys are created at admin.claude.com, and the roles required depend on the key's scopes. Replacement scopes for `read:org_audit` are listed. [[lines 222-233](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/manage-claude/admin-api-keys.md?plain=1#L222-L233)] [[Source](https://platform.claude.com/docs/en/manage-claude/admin-api-keys#keys-under-centralized-management)]

#### [manage-claude/compliance-activity-feed](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/manage-claude/compliance-activity-feed.md) [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed)]

* New "Activities copied to each organization" section: sign-in, sign-out and security-setting activities are copied to linked organizations, visible to single-organization keys but not to parent keys. [[lines 182-204](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/manage-claude/compliance-activity-feed.md?plain=1#L182-L204)] [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed#activities-copied-to-each-organization)]
* Pages can hold fewer than `limit` activities while `has_more` is true, so keep paging. Filtering by `organization_ids[]` excludes account-level activities. [[lines 61-96](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/manage-claude/compliance-activity-feed.md?plain=1#L61-L96)] [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed#filter-activities)]
* `user_actor` does not always mean the user acted, and memory activities with IP `0.0.0.0` mean no address was recorded. [[lines 166-170](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/manage-claude/compliance-activity-feed.md?plain=1#L166-L170)] [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed#understand-the-activity-object)]

#### [managed-agents/environments](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/managed-agents/environments.md) [[Source](https://platform.claude.com/docs/en/managed-agents/environments)]

* New "Risks of allowed hosts" section: host-based network access can let a prompt injection exfiltrate files, with mitigations (`always_ask`/`auto` bash policy, minimal `allowed_hosts`). [[lines 670-690](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/managed-agents/environments.md?plain=1#L670-L690)] [[Source](https://platform.claude.com/docs/en/managed-agents/environments#risks-of-allowed-hosts)]
* New "Go modules" section: limited networking only allows some `GET`/`HEAD` requests to Go module services, and `proxy.golang.org` and `sum.golang.org` are now in the package manager hosts list. [[lines 663-695](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/managed-agents/environments.md?plain=1#L663-L695)] [[Source](https://platform.claude.com/docs/en/managed-agents/environments#package-manager-hosts)]

#### [release-notes/overview](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/release-notes/overview.md) [[Source](https://platform.claude.com/docs/en/release-notes/overview)]

* December 8 entries: Centralized Management out of beta, Compliance API Activity Feed organization copies, and workload authorization grants in beta. [[lines 15-20](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/release-notes/overview.md?plain=1#L15-L20)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#december-8-2026)]
* Compliance Activity Feed now records a `system_actor` (`memory-migration`) on memory activities from the legacy memory migration. [[line 219](https://github.com/gpambrozio/ClaudeDocs/blob/bf29f493e6025cc76d3fd36793ee6cf13e10ceec/docs-md/api/release-notes/overview.md?plain=1#L219)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#september-28-2026)]
