# [Claude docs changes for December 21st, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/53b327d78b791b7689ffe9cafc0d551d10fcc358) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/53b327d78b791b7689ffe9cafc0d551d10fcc358)]

## Executive Summary
- Claude Opus 5.6 and Claude Sonnet 5.6 launched: 1M context, Opus at $4/$20 and Sonnet at $2/$10 per Mtok. New overview, what's-new, migration and prompting pages cover them. Claude Code 2.1.354 makes them the default `opus` and `sonnet` models.
- Both 5.6 models bring breaking changes. Opus 5.6 requires 30-day data retention unless your organization is eligible for zero data retention, and Sonnet 5.6 can't turn thinking off (`between_tools` returns a 400 error). Both return an error when earlier turns are edited, and structured outputs can stop without matching the schema.
- The API docs gain a full "Refusals and fallback" section covering server-side fallback (beta), client-side fallback and fallback credit. Together they let a refused request retry on another model in one call, without paying to cache the conversation twice.
- The extended and adaptive thinking docs were split into a `thinking/` section with pages on adaptive and interleaved thinking, turning thinking off, progress updates, titles, and pricing.
- Claude Code 2.1.354 adds file transfer with connectors, `sandbox.filesystem.ask`, and Shift+Up/Down to set effort. It also fixes many `claude -p`, worktree, model-fallback and cloud-provider (Bedrock, Vertex, Foundry) problems.

## New Claude Code versions

### [2.1.354](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/versions/2.1.354.md)

#### New features

* Added Claude Opus 5.6 (`claude-opus-5-6`) and Claude Sonnet 5.6 (`claude-sonnet-5-6`). Both are now the default Opus and Sonnet on most plans and providers, with 1M context.
* Effort starts at medium on both 5.6 models. Efforts and auto-compact windows saved for 5.5 don't carry over.
* On Enterprise plans, the 5.6 models are off until an admin turns them on.
* Added fast mode for Opus 5.6 on Google Cloud's Agent Platform (Vertex) and Claude Models on Google Cloud (Anthropic managed).
* Added sending local files to connectors that support it, and saving files that connectors offer into `connector-downloads` under `~/.claude/projects`. Team and Enterprise owners must turn on File transfers.
* Added Shift+Up/Down (Apple Terminal: Ctrl+X then = or -) to set effort.
* Added `sandbox.filesystem.ask`: paths that sandboxed commands can't open until you allow them on a prompt.
* Added a notice when you resume a conversation that is still open in the desktop app or another terminal.
* Added a start-up warning and a `/status` line when auto memory's `MEMORY.md` is over its 200-line or 25KB load limit.
* Added horizontal mouse scrolling for wide tables and code blocks in fullscreen (`CLAUDE_CODE_HORIZONTAL_SCROLL=0` to wrap instead), and image thumbnails in the fullscreen transcript in iTerm2 3.7.9 and later.
* [VSCode] Added optional system notifications (`claudeCode.systemNotifications`) and a warning when prompt caching is turned off.
* [Code Review] Added optional monthly spend limits per repository in admin settings.

#### Existing feature improvements

* `/goal` accepts up to 8,000 characters (was 4,000), stops sooner once the goal is met, and says when only a limit ended it.
* Subagents are less likely to look for another way after you decline a tool call, and are told files may have changed when resumed after a usage limit.
* `/doctor prompt-audit` now checks saved memories for writing-style rules that make Claude's writing worse.
* Sandbox permission prompts in fullscreen mode can be answered by clicking.
* The `/claude-api` skill was updated for Opus 5.6 and Sonnet 5.6, and can install the `ant` CLI in one line.
* Provider and model selection changes:
  * Foundry defaults to Sonnet 5.6.
  * Bedrock stays on older models in the EU, Japan and Australia until they have a 5.6 profile.
  * Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) and Bedrock Mantle fall back to an older Opus or Sonnet when the account lacks the new one.
  * `enforceAvailableModels` keeps the previous default when the new one isn't allowed.
* The Claude apps gateway stays on the 5.5 models until an admin lists 5.6 under `models`.
* The default Opus requires data retention unless your organization is confirmed for zero data retention. To stay on Opus 5.5, set `ANTHROPIC_DEFAULT_OPUS_MODEL`.
* Breaking: Sonnet 5.6 errors if `CLAUDE_CODE_EXTRA_BODY` sets thinking to `disabled` or `between_tools`.
* `mcp_tool` hooks now retry instead of blocking when their server restarts. Set `"onFailure": "block"` to block if the retry fails.
* Plugins installed from npm need npm 7 or later.
* @-mentions leave out some symlinks that lead outside the project.
* `/rewind` keeps the current permission mode.
* Managed `PostToolUse` hooks can no longer turn a failed tool call into a success.
* Removed the "Sandbox blocked" line above the input.

#### Major bug fixes

* Fixed `/code-review --base <branch>` often reviewing the branch instead of your own changes (regression in 2.1.349).
* Fixed several `claude -p` problems: exiting before background subagents reported back, stopping them after 10 minutes, printing no reply on SIGTERM, "No messages returned from query", and `--json-schema` returning no structured output.
* Fixed prompt cache misses after restart in `claude -p` and Agent SDK sessions.
* Fixed `/usage` Stats token totals being two to three times too high.
* Fixed worktree data loss: deleting a background session removed another session's uncommitted changes, and resumed background subagents could edit the main checkout. Also fixed Remote Control deleting a returning session's worktree.
* Fixed saves over sshfs corrupting files.
* Fixed subagents limited to Read, Grep and Glob receiving recent messages in auto mode.
* Fixed several model-selection and fallback failures on Bedrock, Vertex, Foundry and gateways, including a `--fallback-model` list being unavailable, `/model` replacing saved aliases with fixed IDs, and `claude --model default` failing.
* Fixed long replies on Foundry, Vertex and Bedrock being cut off after 5 minutes.
* Fixed unexpected logouts and 401 errors caused by a leftover `.oauth_refresh.lock` folder.
* Fixed MCP sign-in problems with Microsoft Entra ID and `claude mcp login` signing out when run without a terminal.
* Fixed Windows failures: long Bash and PowerShell commands being refused, and "EMFILE: too many open files" in auto mode.
* Reverted letting `SubagentStop` hooks block structured output (added in 2.1.353). Use a `PreToolUse` hook on `StructuredOutput`.

-----

## Claude Code changes

### New Documents

None.

### Changed documents

#### [advisor](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/advisor.md) [[Source](https://code.claude.com/docs/en/advisor)]

* Advisor model guidance was updated for the 5.6 models.

#### [amazon-bedrock](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/amazon-bedrock.md) [[Source](https://code.claude.com/docs/en/amazon-bedrock)]

* Documents the Opus 5.6 and Sonnet 5.6 model IDs, regional profile behavior, the `global` fallback, and quota advice.

#### [chrome](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/chrome.md) [[Source](https://code.claude.com/docs/en/chrome)]

* The page was reorganized. The tab-group closing details, the capabilities list and a browser note were removed from the introduction.

#### [claude-apps-gateway-config](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/claude-apps-gateway-config.md) [[Source](https://code.claude.com/docs/en/claude-apps-gateway-config)]

* New "Offer Opus 5.6 or Sonnet 5.6" section: it requires Claude Code v2.1.354 or later on the gateway, listing the model by built-in ID before older entries, and updating upstream or policy allowlists. It includes a Bedrock `gateway.yaml` example. [[lines 1119-1169](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/claude-apps-gateway-config.md?plain=1#L1119-L1169)] [[Source](https://code.claude.com/docs/en/claude-apps-gateway-config#offer-opus-56-or-sonnet-56)]
* Claude Platform on AWS now needs a `models:` block to route 5.6 models. [[line 697](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/claude-apps-gateway-config.md?plain=1#L697)] [[Source](https://code.claude.com/docs/en/claude-apps-gateway-config#claude-platform-on-aws)]
* Explains how to offer a model that only one team's upstream has, using a custom ID. [[line 924](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/claude-apps-gateway-config.md?plain=1#L924)] [[Source](https://code.claude.com/docs/en/claude-apps-gateway-config#send-each-team-to-its-own-upstream)]

#### [computer-use](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/computer-use.md) [[Source](https://code.claude.com/docs/en/computer-use)]

* New "Background and full control" section: on macOS 15 or later with v2.1.340 or later you can keep using your Mac while Claude works in the background, and Claude asks before taking full control. [[line 117](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/computer-use.md?plain=1#L117)] [[Source](https://code.claude.com/docs/en/computer-use#background-and-full-control)]

#### [desktop-ssh-admin](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/desktop-ssh-admin.md) [[Source](https://code.claude.com/docs/en/desktop-ssh-admin)]

* The remote cleanup procedure was split into two steps: end Claude Code processes first, then Desktop's helper. It also adds a pointer for ending processes left on the machine. [[lines 189-215](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/desktop-ssh-admin.md?plain=1#L189-L215)] [[Source](https://code.claude.com/docs/en/desktop-ssh-admin#when-claude-desktops-processes-on-a-remote-machine-stop)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* Environment variable entries were updated for the 5.6 models and related behavior.

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Expanded error documentation, including model availability errors.

#### [fast-mode](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/fast-mode.md) [[Source](https://code.claude.com/docs/en/fast-mode)]

* Fast mode isn't generally available for Opus 5.6 on the Anthropic API, and a new "Opus 5.6 and fast mode" section explains this. On subscription plans fast mode bills to usage credits only. [[line 25](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/fast-mode.md?plain=1#L25)] [[Source](https://code.claude.com/docs/en/fast-mode#speed-up-responses-with-fast-mode)]
* The Opus 4.7 deprecation and pricing bullets were removed. The toggle list now includes the VS Code command, and a `claude -p --settings '{"fastMode": true}'` example was added. [[lines 38-60](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/fast-mode.md?plain=1#L38-L60)] [[Source](https://code.claude.com/docs/en/fast-mode#toggle-fast-mode)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* New common hook input fields `model` and `context_window` (v2.1.345 or later). [[line 790](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/hooks.md?plain=1#L790)] [[Source](https://code.claude.com/docs/en/hooks#common-input-fields)]
* Agent SDK callback hooks can resume a deferred tool call by calling `query()` with the session ID and no new prompt, with Python and TypeScript examples. [[lines 2248-2279](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/hooks.md?plain=1#L2248-L2279)] [[Source](https://code.claude.com/docs/en/hooks#defer-a-tool-call-for-later)]
* When structured output matches the schema, the turn can end even if a `Stop` hook blocks or returns `additionalContext`. [[line 3126](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/hooks.md?plain=1#L3126)] [[Source](https://code.claude.com/docs/en/hooks#stop-decision-control)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* New introduction explaining why a session may run on a different model: an admin default or block, or a fallback after unavailability or a safety classifier. [[line 19](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/model-config.md?plain=1#L19)] [[Source](https://code.claude.com/docs/en/model-config#model-configuration)]
* The alias table now resolves `opus` and `sonnet` to 5.6 on every provider, with the Claude apps gateway set by the gateway, and the `sonnet[1m]` note was updated. [[lines 55-70](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/model-config.md?plain=1#L55-L70)] [[Source](https://code.claude.com/docs/en/model-config#model-aliases)]
* Substantial reworking of the rest of the page, including the default model setting, allowlist enforcement and fallback models.

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* "When your model doesn't review" became a "Troubleshoot your classifier model" checklist, in order of cause. Claude Code now rejects Opus 5 or later and Sonnet 5.5 or later as the auto mode classifier. [[lines 460-487](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/permission-modes.md?plain=1#L460-L487)] [[Source](https://code.claude.com/docs/en/permission-modes#default-classifier-model)]
* The total auto mode block counter resets when Claude Code asks for approval at 20 blocks. [[line 621](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/permission-modes.md?plain=1#L621)] [[Source](https://code.claude.com/docs/en/permission-modes#repeated-block-thresholds)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* `enforceAvailableModels: true` now applies a non-empty `availableModels` list to **Default** too, with a note for Claude apps gateway sessions. [[line 437](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/settings-reference.md?plain=1#L437)] [[Source](https://code.claude.com/docs/en/settings-reference#enforceavailablemodels)]
* File checkpointing: `false` only applies to interactive terminal sessions. To stop snapshots in VS Code and the desktop app, use `CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING`. [[lines 2643-2666](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/settings-reference.md?plain=1#L2643-L2666)] [[Source](https://code.claude.com/docs/en/settings-reference#filecheckpointingenabled)]

#### [sub-agents](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/sub-agents.md) [[Source](https://code.claude.com/docs/en/sub-agents)]

* The default concurrent subagent limit now depends on memory (64 above 4 GB, otherwise 32), as of v2.1.349. [[lines 1127-1136](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/sub-agents.md?plain=1#L1127-L1136)] [[Source](https://code.claude.com/docs/en/sub-agents#concurrent-subagent-limit)]
* Subagent memory examples now @-mention the subagent. [[lines 709-710](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/sub-agents.md?plain=1#L709-L710)] [[Source](https://code.claude.com/docs/en/sub-agents#persistent-memory-tips)]
* The built-in `claude-code-guide` agent can switch models when the default Haiku isn't available. [[line 87](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/sub-agents.md?plain=1#L87)] [[Source](https://code.claude.com/docs/en/sub-agents#built-in-subagents)]

#### [tools-reference](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/tools-reference.md) [[Source](https://code.claude.com/docs/en/tools-reference)]

* The Bash tool intro now links to timeouts, background commands and the Linux/WSL memory limit. [[line 159](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/tools-reference.md?plain=1#L159)] [[Source](https://code.claude.com/docs/en/tools-reference#bash-tool-behavior)]
* New "Read-only commands on Windows" section: some read-only Bash commands run inside Claude Code without starting the programs they name, which matters to audit tools. [[line 274](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/tools-reference.md?plain=1#L274)] [[Source](https://code.claude.com/docs/en/tools-reference#read-only-commands-on-windows)]
* On v2.1.352 or later, EnterWorktree has a self-hosted environment note. [[line 337](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/tools-reference.md?plain=1#L337)] [[Source](https://code.claude.com/docs/en/tools-reference#enterworktree-tool-behavior)]

#### Other changed documents

* [claude-projects](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/claude-projects.md): "Continue in project" and "Move to project" are now available on Team plans (cloud sessions) and described together.
* [google-vertex-ai](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/google-vertex-ai.md): 5.6 regions, `VERTEX_REGION_CLAUDE_5_6_OPUS` and `VERTEX_REGION_CLAUDE_5_6_SONNET`, and fast mode.
* [llm-gateway-connect](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/llm-gateway-connect.md) and [llm-gateway-protocol](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/llm-gateway-protocol.md): updated for the new default models.
* [best-practices](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/best-practices.md), [headless](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/headless.md), [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/mcp.md), [plugin-evals](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/plugin-evals.md), [plugins/cli-reference](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/plugins/cli-reference.md), [prompt-caching](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/prompt-caching.md), [remote-control](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/remote-control.md), [server-managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/server-managed-settings.md), [web-quickstart](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/web-quickstart.md) and [worktrees](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/claude-code/worktrees.md): moderate edits aligned with 2.1.354 behavior. I did not review these diffs line by line.

-----

## API changes

### New Documents

#### [models/opus-5-6/overview](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/models/opus-5-6/overview.md) [[Source](https://platform.claude.com/docs/en/models/opus-5-6/overview)]

Claude Opus 5.6 (`claude-opus-5-6`), released December 21, 2026, is built for long-running agentic coding and knowledge work. It has a 1M context window, 128K max output, and $4/$20 per MTok pricing. Adaptive thinking is always on, and 30-day data retention is required unless your organization is eligible for zero data retention. The page lists model IDs on every platform.

#### [models/opus-5-6/whats-new-opus-5-6](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/models/opus-5-6/whats-new-opus-5-6.md) [[Source](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6)]

Lists breaking changes from Opus 5.5:
* 30-day retention is required.
* Editing earlier turns returns an "bound to a different conversation" error by default.
* Structured outputs can stop without matching the schema, and most nonstandard schema keywords return an error.
* Computer use on Bedrock needs the toolset.
* Some MCP server names are rejected.
* Fast mode requests can error.
* Extended batch output isn't available.

#### [models/opus-5-6/migration-guide](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/models/opus-5-6/migration-guide.md) [[Source](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide)]

Step-by-step migration from earlier models to Opus 5.6, including per-platform model IDs and data retention checks.

#### [models/sonnet-5-6/overview](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/models/sonnet-5-6/overview.md) [[Source](https://platform.claude.com/docs/en/models/sonnet-5-6/overview)]

Claude Sonnet 5.6 (`claude-sonnet-5-6`) overview: the best combination of speed and intelligence for well-scoped coding, agent and enterprise workloads, with 1M context and $2/$10 per MTok pricing.

#### [models/sonnet-5-6/whats-new-sonnet-5-6](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/models/sonnet-5-6/whats-new-sonnet-5-6.md) [[Source](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6)]

Sonnet 5.6 defaults to `medium` effort, where Sonnet 5.5 defaults to `high`. Breaking changes:
* Thinking can't be disabled, and `between_tools` returns a 400 error.
* Responses can start with thinking blocks.
* Editing earlier turns errors by default.
* Schema checks are stricter.
* Computer use requires the toolset.
* The advisor tool accepts fewer advisors.
* Some MCP server names are rejected.
* Extended batch output isn't available.

#### [models/sonnet-5-6/migration-guide](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/models/sonnet-5-6/migration-guide.md) [[Source](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide)]

Migration steps to Sonnet 5.6, including how to move thinking-off use cases to adaptive thinking at `low` effort.

#### [build-with-claude/prompt-engineering/prompting-claude-opus-5-6](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/prompt-engineering/prompting-claude-opus-5-6.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6)]

Prompting guidance for Opus 5.6.

#### [build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5-6)]

Prompting guidance for Sonnet 5.6.

#### [release-notes/system-prompts/claude-opus-5-6](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/release-notes/system-prompts/claude-opus-5-6.md) [[Source](https://platform.claude.com/docs/en/release-notes/system-prompts/claude-opus-5-6)]

System prompt release notes for Opus 5.6. A matching page, [claude-sonnet-5-6](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/release-notes/system-prompts/claude-sonnet-5-6.md), covers Sonnet 5.6.

#### [build-with-claude/refusals-and-fallback/server-side-fallback](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/refusals-and-fallback/server-side-fallback.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback)]

Server-side fallback (beta, `server-side-fallback-2026-07-01`) has the API retry a request refused by a safety classifier on another model within the same call, and return one response that names the model that answered. It's available on the Messages API on the Claude API and Claude Models on Google Cloud (Anthropic managed). Subpages cover requests, responses, pricing and troubleshooting.

#### [build-with-claude/refusals-and-fallback/client-side-fallback](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/refusals-and-fallback/client-side-fallback.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/client-side-fallback)]

SDK-driven fallback for when you want the client to retry, or when server-side fallback isn't available for your model or platform. Subpages cover the reference and troubleshooting.

#### [build-with-claude/refusals-and-fallback/reference](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/refusals-and-fallback/reference.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference)]

Reference for refusal categories, fallback models, fast mode and responses. The section also adds pages for pricing and troubleshooting. Worked examples cover retrying on another model, streaming with server-side fallback, retrying refused batch requests, and recovering from a rejected fallback credit retry.

#### [build-with-claude/fallback-credit/pricing](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/fallback-credit/pricing.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/fallback-credit/pricing)]

Pricing for fallback credit. The credit lets a retry after a refusal be billed as if the conversation had been on the second model from the start, so you don't pay to cache it twice. The token returned by the refusal can also let the second model continue a partial answer. Companion pages [redemption](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/fallback-credit/redemption.md) and [troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/fallback-credit/troubleshooting.md) were split out of the main fallback-credit page.

#### [build-with-claude/thinking/adaptive](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/thinking/adaptive.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/thinking/adaptive)]

Adaptive thinking: Claude decides per request whether and how much to think, steered by effort and the prompt. The new `thinking/` section also adds pages for interleaved thinking, turning thinking off (with troubleshooting), progress updates, titles, pricing, an FAQ, a reference (blocks, configuration, context and caching, tool use), and examples such as comparing effort levels and streaming thinking summaries.

#### [build-with-claude/extended-thinking/migration](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/extended-thinking/migration.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking/migration)]

Migration guide for the extended-thinking setup, plus new [reference](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/extended-thinking/reference.md) and [troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/extended-thinking/troubleshooting.md) pages.

#### [build-with-claude/structured-outputs/later-models](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/structured-outputs/later-models.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/later-models)]

Explains structured output behavior on later models, where output can stop without matching your schema. A related page is [output-that-never-matches](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/structured-outputs/output-that-never-matches.md).

#### [manage-claude/academy-enrollments](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/manage-claude/academy-enrollments.md) [[Source](https://platform.claude.com/docs/en/manage-claude/academy-enrollments)]

Shows how to read Claude Academy enrollments with the Admin API. It lists which Enterprise members took which courses, paginated and ordered by last change so a later run can read only what changed. It needs an Enterprise Admin API key with the `read:academy` scope, and isn't available to HIPAA-enabled organizations. A [fields-and-rules](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/manage-claude/academy-enrollments/fields-and-rules.md) subpage covers the response fields.

#### [manage-claude/user-profiles/offer-zero-data-retention](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/manage-claude/user-profiles/offer-zero-data-retention.md) [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/offer-zero-data-retention)]

New page about offering zero data retention through user profiles.

### Changed documents

#### [about-claude/models/choosing-a-model](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/about-claude/models/choosing-a-model.md) [[Source](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model)]

* Model comparison updated to include Opus 5.6 and Sonnet 5.6.

#### [about-claude/pricing](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/about-claude/pricing.md) [[Source](https://platform.claude.com/docs/en/about-claude/pricing)]

* Added pricing for Opus 5.6 ($4/$20 per MTok) and Sonnet 5.6 ($2/$10 per MTok).

#### [about-claude/model-deprecations](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/about-claude/model-deprecations.md) [[Source](https://platform.claude.com/docs/en/about-claude/model-deprecations)]

* Deprecation entries updated alongside the 5.6 release.

#### [agents-and-tools/mcp-connector](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/agents-and-tools/mcp-connector.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector)]

* Substantial edits, including the restriction on some MCP server names returning an error on the 5.6 models.

#### [agents-and-tools/tool-use/advisor-tool](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/agents-and-tools/tool-use/advisor-tool.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)]

* Updated for 5.6, with Sonnet 5.6 accepting fewer advisors.

#### [agents-and-tools/tool-use/computer-use-tool](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/agents-and-tools/tool-use/computer-use-tool.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)]

* Notes that computer use requires the toolset on the 5.6 models (and on Bedrock for Opus 5.6).

#### [agents-and-tools/tool-use/strict-tool-use](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/agents-and-tools/tool-use/strict-tool-use.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)]

* Updated for stricter schema keyword handling on later models.

#### [agents-and-tools/tool-use/*](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/agents-and-tools/tool-use/overview.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)]

* Many other tool-use pages were revised, among them build-a-tool-using-agent, code-execution-tool, text-editor-tool, tool-runner, web-fetch-tool, web-search-tool and the async-tool pages. I did not review these diffs line by line.

#### [api/errors](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/api/errors.md) [[Source](https://platform.claude.com/docs/en/api/errors)]

* New and revised error entries for the 5.6 models, including the data retention 400 error, and edits to [handle-errors](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/api/handle-errors.md).

#### [api/beta-headers](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/api/beta-headers.md) [[Source](https://platform.claude.com/docs/en/api/beta-headers)]

* Beta header list updated, including `server-side-fallback-2026-07-01` and `fallback-credit-2026-07-01`.

#### [api/beta/compliance/review/items](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/api/beta/compliance/review/items.md) [[Source](https://platform.claude.com/docs/en/api/beta/compliance/review/items)]

* Compliance review items reference expanded.

#### [build-with-claude/effort](https://github.com/gpambrozo/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/effort.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/effort)]

* Effort docs updated for the 5.6 defaults (Sonnet 5.6 defaults to `medium`).

#### [build-with-claude/extended-thinking](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/extended-thinking.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)]

* Much of the content moved into the new `extended-thinking/` and `thinking/` pages, so this page shrank by hundreds of lines.

#### [build-with-claude/fallback-credit](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/fallback-credit.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/fallback-credit)]

* Condensed. Pricing, redemption and troubleshooting moved to subpages, and 5.6 models were added to the supported-model list.

#### [build-with-claude/handling-stop-reasons](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/handling-stop-reasons.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons)]

* Heavily revised, with refusal handling linked to the new fallback pages.

#### [build-with-claude/claude-on-amazon-bedrock-legacy](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/claude-on-amazon-bedrock-legacy.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy)]

* Large revision with the 5.6 model IDs.

#### [build-with-claude/claude-in-microsoft-foundry](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/claude-in-microsoft-foundry.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry)]

* Updated for 5.6, along with the Google Cloud pages [anthropic-managed](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/claude-models-on-google-cloud/anthropic-managed.md) and [google-managed](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/claude-models-on-google-cloud/google-managed.md), and [claude-platform-on-aws](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/claude-platform-on-aws.md).

#### [build-with-claude/mid-conversation-system-messages](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/mid-conversation-system-messages.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages)]

* Revised, along with the related [message-threads](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/message-threads.md) page.

#### [build-with-claude/prompt-caching](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/prompt-caching.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)]

* Revised, along with [cache-diagnostics](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/cache-diagnostics.md).

#### [build-with-claude/preserved-thinking](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/preserved-thinking.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)]

* Updated for the "bound to a different conversation" 400 error on 5.6 models, with a new [fix page](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/preserved-thinking/fix-bound-to-a-different-conversation.md) and [prefix-checks](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/preserved-thinking/prefix-checks.md).

#### Compaction, context editing and other build-with-claude pages

* The compaction pages ([threshold](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/compaction-threshold.md), [on-demand](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/compaction-on-demand.md), [keep-recent-turns](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/compaction-keep-recent-turns.md), [background](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/compaction-background.md)), [context-editing](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/context-editing.md), [citations](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/citations.md), [batch-processing](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/batch-processing.md) (extended batch output isn't available on 5.6), [pdf-support](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/pdf-support.md), [files](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/files.md) and [multilingual-support](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/multilingual-support.md) were revised. I did not review these diffs line by line.

#### [build-with-claude/prompt-engineering/claude-prompting-best-practices](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/build-with-claude/prompt-engineering/claude-prompting-best-practices.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)]

* Updated for the 5.6 models, with smaller edits to the per-model prompting pages for Fable 5.x, Opus 5.x, Sonnet 5.5 and Haiku 5.5.

#### [agents-and-tools/agent-skills/quickstart](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/agents-and-tools/agent-skills/quickstart.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/quickstart)]

* Revised quickstart, with a small edit to the [claude-api-skill](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/agents-and-tools/agent-skills/claude-api-skill.md) page.

#### [api/rate-limits](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/api/rate-limits.md) [[Source](https://platform.claude.com/docs/en/api/rate-limits)]

* Rate limit tables updated for the new models.

#### [api/messages/create](https://github.com/gpambrozio/ClaudeDocs/blob/53b327d78b791b7689ffe9cafc0d551d10fcc358/docs-md/api/api/messages/create.md) [[Source](https://platform.claude.com/docs/en/api/messages/create)]

* The Messages API reference was updated with the new model IDs, as were the beta Messages and Batches reference pages. The Agents and Sessions beta endpoint pages and the per-language SDK reference pages received small mechanical edits.
