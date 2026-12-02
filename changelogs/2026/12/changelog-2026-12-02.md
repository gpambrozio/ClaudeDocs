# [Claude docs changes for December 2nd, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5)]

## Executive Summary
- Claude Code 2.1.334 adds a search box to `/model`, `/desktop` on Windows Arm, an Auto-compact window row in `/config`, folder-level `REVIEW.md` support in `/code-review`, and many session, worktree and plugin fixes.
- Claude Managed Agents is now documented for Amazon Bedrock, with a new setup page and a Bedrock regions list.
- `claude mcp add --web` adds a remote MCP server to your claude.ai account as a connector from the terminal.
- New auto-compaction docs: on 1M-context models, `auto` compacts near 400K tokens by default. Haiku 5.5 now has a higher per-token price for prompts over 100K tokens.
- HIPAA readiness now covers Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed). The External Storage docs also gained authentication and error details.

## New Claude Code versions

### [2.1.334](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/versions/2.1.334.md)

#### New features

* `/model` has a search box when the list has more than 25 models. It matches names and model IDs.
* `/desktop` and `claude --desktop` now work on Windows Arm computers.
* `/config` has an Auto-compact window row that shows and changes the size `/autocompact` sets.
* Mods can use `placement: "full"` and `Client` `autoFocus` so a pane fills the terminal in fullscreen mode.
* `modelPricing` gained `cacheWrite5m`, `cacheWrite1h` and, for Haiku 5.5, `longPrompt`. Gateway `pricing.overrides` gained `cache_write_5m`, `cache_write_1h` and `long_prompt`.
* `/code-review` follows `REVIEW.md` files in folders above a committed change.
* `claude gateway --config <file> --check config` validates a config file without starting the gateway. A start now reports a bad managed policy before it connects to Postgres.
* Self-hosted runner: the orchestrator accepts `--health-host 127.0.0.1`.

#### Existing feature improvements

* Requests with thinking turned off on models that don't accept that are resent without the setting.
* A gateway that rewrites API errors no longer leaves a session stuck. An unknown 400 or 422 is silently resent, then resent without earlier thinking. `CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE=1` turns this off.
* A message the session can't display now shows a placeholder instead of exiting Claude Code.
* The computer use permissions panel updates as you grant each permission.
* Self-hosted runner calls now end after 60 seconds by default.

#### Major bug fixes

* Fixed worktrees starting from the wrong branch, and resuming an unchanged worktree dropping an unpushed commit.
* Fixed needless auto-compaction and false "Prompt is too long" errors after a response hit the output token limit.
* Fixed a session failing on every request after a tool call with a non-object input.
* Fixed plugins enabled through `--settings` or user settings not loading on the second start, and a plugin's SessionStart hook being skipped when the plugin loaded late.
* Fixed mTLS sessions switching to expired certificate files after a temporary HTTP 400.
* Fixed `--continue` not restoring the permission mode and worktree of sessions that held only slash commands.
* Fixed `claude purge` reporting success when the history file is a symlink.
* Fixed the Claude apps gateway dropping telemetry exports and delaying model requests when one collector failed.
* macOS: fixed `git` certificate checks failing in sandboxed commands behind a corporate CA.

-----

## Claude Code changes

### Changed documents

#### [cli-reference](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/cli-reference.md) [[Source](https://code.claude.com/docs/en/cli-reference)]

* Updated for the new 2.1.334 CLI behavior, including the `--safe-mode` flag for background sessions.

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* New variables:
  * `CLAUDE_CODE_ATTRIBUTION_PROJECT` [[line 209](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/env-vars.md?plain=1#L209)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
  * `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` [[line 334](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/env-vars.md?plain=1#L334)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
  * `CLAUDE_CODE_SAFE_MODE` [[line 393](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/env-vars.md?plain=1#L393)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
  * `CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS` [[line 435](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/env-vars.md?plain=1#L435)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
  * `CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE` [[line 276](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/env-vars.md?plain=1#L276)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
  * `CLAUDE_CODE_DISABLE_NOTIFICATION_PRESENCE_CHECK`, `CLAUDE_CODE_DISABLE_SUBSTITUTION_RM_PROMPT`, `CLAUDE_CODE_OTEL_SHUTDOWN_TIMEOUT_MS`, `CLAUDE_CLIENT_PRESENCE_FILE` and `DISABLE_DOCTOR_COMMAND`
* Turning off non-essential fetching now also blocks `claude mcp add --web`. [[line 610](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/env-vars.md?plain=1#L610)] [[Source](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* New section on adding a connector to your claude.ai account from the terminal with `claude mcp add --web`. It covers the browser flow and Team/Enterprise steps. [[lines 1490-1581](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/mcp.md?plain=1#L1490-L1581)] [[Source](https://code.claude.com/docs/en/mcp#add-a-connector-from-your-terminal)]
* Documented how MCP tasks that ask questions behave in VS Code and the desktop app unless an `Elicitation` hook accepts the request. [[line 571](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/mcp.md?plain=1#L571)] [[Source](https://code.claude.com/docs/en/mcp#mcp-tasks-in-vs-code-and-the-desktop-app)]
* Added where to add claude.ai connectors, and a note on connectors Anthropic provides itself, such as Claude Docs. [[lines 1444-1460](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/mcp.md?plain=1#L1444-L1460)] [[Source](https://code.claude.com/docs/en/mcp#use-mcp-servers-from-claudeai)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* New section explaining that on 1M-context models the default `auto` auto-compact window compacts near 400K tokens. It shows the notice and how to run past 400K. [[lines 942-996](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/model-config.md?plain=1#L942-L996)] [[Source](https://code.claude.com/docs/en/model-config#compaction-near-400k-on-a-1m-model)]
* Haiku 5.5 costs more per token for prompts longer than 100K tokens. [[line 888](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/model-config.md?plain=1#L888)] [[Source](https://code.claude.com/docs/en/model-config#haiku-55-context-window-and-pricing)]
* `/model` overrides a model set in project or managed settings until the next new session. [[line 193](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/model-config.md?plain=1#L193)] [[Source](https://code.claude.com/docs/en/model-config#setting-your-model)]
* Clarified how the `availableModels` list applies to Cowork and unified conversations on Team and Enterprise plans. [[lines 337-347](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/model-config.md?plain=1#L337-L347)] [[Source](https://code.claude.com/docs/en/model-config#when-the-allowlist-limits-cowork)]
* Listed the session types where the mid-session model prompt does not appear. [[line 107](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/model-config.md?plain=1#L107)] [[Source](https://code.claude.com/docs/en/model-config#fable-and-usage-credits)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* New `attributionProject` and `attributionProjectPolicy` settings report usage under a claude.ai Project. They require v2.1.305 or later. [[lines 5587-5662](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/settings-reference.md?plain=1#L5587-L5662)] [[Source](https://code.claude.com/docs/en/settings-reference#attributionproject)]
* `enabledPlugins`: a marketplace plugin with no entry stays off, and installing one writes its entry from `defaultEnabled`. [[line 4251](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/settings-reference.md?plain=1#L4251)] [[Source](https://code.claude.com/docs/en/settings-reference#enabledplugins)]
* Auto-compact docs now say the default window is tuned for your model. [[line 2344](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/settings-reference.md?plain=1#L2344)] [[Source](https://code.claude.com/docs/en/settings-reference#autocompactwindow)]
* Fast mode is supported on Fable 5.2, Opus 5.5 and Opus 5. [[line 452](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/settings-reference.md?plain=1#L452)] [[Source](https://code.claude.com/docs/en/settings-reference#fastmode)]

#### [sub-agents](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/sub-agents.md) [[Source](https://code.claude.com/docs/en/sub-agents)]

* At least 20 subagents can run at once. The limit is configurable with `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`. [[line 1109](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/sub-agents.md?plain=1#L1109)] [[Source](https://code.claude.com/docs/en/sub-agents#concurrent-subagent-limit)]
* Subagents compact automatically as their own context nears the auto-compact window. [[line 1207](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/sub-agents.md?plain=1#L1207)] [[Source](https://code.claude.com/docs/en/sub-agents#auto-compaction)]
* Explore and Plan agents include Bash and MCP tools. Hook examples now warn that the SQL-blocking hook still lets other writes through. [[line 38](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/sub-agents.md?plain=1#L38)] [[Source](https://code.claude.com/docs/en/sub-agents#built-in-subagents)]
* Memory adds Read, Write and Edit to the subagent's tools. [[line 693](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/sub-agents.md?plain=1#L693)] [[Source](https://code.claude.com/docs/en/sub-agents#enable-persistent-memory)]
* Plugin subagents appear in the typeahead under scoped names. [[line 896](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/sub-agents.md?plain=1#L896)] [[Source](https://code.claude.com/docs/en/sub-agents#invoke-subagents-explicitly)]

#### [tools-reference](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/tools-reference.md) [[Source](https://code.claude.com/docs/en/tools-reference)]

* Added the `RemoteTrigger` tool for cloud scheduled tasks and the `ShareOnboardingGuide` tool for `/team-onboarding`. [[line 46](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/tools-reference.md?plain=1#L46)] [[Source](https://code.claude.com/docs/en/tools-reference#tools-reference)]
* New "non-UTF-8 files" behavior: Edit, Write and NotebookEdit refuse to change files that aren't valid UTF-8. [[line 277](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/tools-reference.md?plain=1#L277)] [[Source](https://code.claude.com/docs/en/tools-reference#non-utf-8-files)]

#### [vs-code](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/vs-code.md) [[Source](https://code.claude.com/docs/en/vs-code)]

* Added Switch model, `/export`, and a Focus view toggle (`Ctrl+Option+F` / `Ctrl+Alt+F`). [[lines 131-159](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/vs-code.md?plain=1#L131-L159)] [[Source](https://code.claude.com/docs/en/vs-code#use-the-prompt-box)]
* Added "Fork session from here" and "Fork session and rewind code" checkpoint options. [[lines 371-373](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/vs-code.md?plain=1#L371-L373)] [[Source](https://code.claude.com/docs/en/vs-code#rewind-with-checkpoints)]
* Documented the "session still open somewhere else" notice and the **Open here anyway** option. [[lines 309-317](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/vs-code.md?plain=1#L309-L317)] [[Source](https://code.claude.com/docs/en/vs-code#the-conversation-is-still-open-somewhere-else)]
* New Focus Last Message and New Session shortcuts, and the `promptSuggestions` setting. [[lines 679-691](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/vs-code.md?plain=1#L679-L691)] [[line 777](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/vs-code.md?plain=1#L777)] [[Source](https://code.claude.com/docs/en/vs-code#vs-code-commands-and-shortcuts)]

#### [worktrees](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/worktrees.md) [[Source](https://code.claude.com/docs/en/worktrees)]

* Spelled out the conditions under which reopening a worktree resets it to the default branch. The reset needs no uncommitted changes and no unmerged commits, and it is skipped when the state can't be verified. [[lines 236-250](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/claude-code/worktrees.md?plain=1#L236-L250)] [[Source](https://code.claude.com/docs/en/worktrees#reuse-a-worktree-name)]

#### Other Claude Code pages with smaller updates

* `desktop`, `errors`, `llm-gateway-protocol`, `server-managed-settings`, `monitoring-usage`, `plugins/dependencies`, `plugins/publish`, `plugins/mods/troubleshoot`, `ship-command`, `pr-steward-*` and `hooks-guide` received clarifications and small additions.

-----

## API changes

### New Documents

#### [managed-agents/amazon-bedrock](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/managed-agents/amazon-bedrock.md) [[Source](https://platform.claude.com/docs/en/managed-agents/amazon-bedrock)]

New page on running Claude Managed Agents on Amazon Bedrock, where AWS operates and bills it. It covers AWS account setup, installing the SDK, and environment variables (`AWS_REGION`, `ANTHROPIC_BEDROCK_REGION`). It shows how to create the `AnthropicBedrock` client in each language and the default permission policies. It also covers AgentCore Runtime and Gateway and EventBridge scheduling.

### Changed documents

#### [api/compliance (activities, apps, projects)](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/api/compliance/apps.md) [[Source](https://platform.claude.com/docs/en/api/compliance/apps)]

* Large regeneration of the Compliance API reference: `compliance.md`, `compliance/activities.md` and `compliance/activities/list.md`.
* Project-ID filters no longer say `claude_proj_` IDs are required. Coordinated projects hold no chats.
* The file download endpoint also serves `project_file` IDs. [[line 852](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/api/compliance/apps.md?plain=1#L852)] [[Source](https://platform.claude.com/docs/en/api/compliance/apps#path-parameters)]
* Project list pages can hold fewer than `limit` items, even none, while `has_more` is true. [[line 1215](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/api/compliance/apps.md?plain=1#L1215)] [[Source](https://platform.claude.com/docs/en/api/compliance/apps#returns)]

#### [build-with-claude/claude-in-amazon-bedrock](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/build-with-claude/claude-in-amazon-bedrock.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock)]

* Claude Managed Agents is now available on Amazon Bedrock. The page links to the new setup page and lists the supported AWS regions. [[lines 403-472](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/build-with-claude/claude-in-amazon-bedrock.md?plain=1#L403-L472)] [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock#claude-managed-agents)]
* Java SDK bumped to 3.16.0. The `ant` CLI doesn't sign requests for the `bedrock-mantle` endpoint. [[line 192](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/build-with-claude/claude-in-amazon-bedrock.md?plain=1#L192)] [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock#making-your-first-request)]

#### [build-with-claude/claude-on-amazon-bedrock-legacy](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/build-with-claude/claude-on-amazon-bedrock-legacy.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy)]

* Substantially revised, including how to call the `bedrock-runtime` endpoint from the CLI.

#### [build-with-claude/claude-platform-on-aws](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/build-with-claude/claude-platform-on-aws.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws)]

* Added HIPAA readiness requirements for Claude Platform on AWS.

#### [build-with-claude/claude-models-on-google-cloud/anthropic-managed](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/build-with-claude/claude-models-on-google-cloud/anthropic-managed.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed)]

* Added HIPAA readiness requirements for Claude Models on Google Cloud (Anthropic managed).

#### [manage-claude/api-and-data-retention](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/manage-claude/api-and-data-retention.md) [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)]

* HIPAA readiness now applies to Claude Platform on AWS and Claude Models on Google Cloud (Anthropic managed). [[line 60](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L60)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#what-hipaa-readiness-covers)]
* Self-serve HIPAA isn't available to organizations with ZDR. Controls can take up to an hour to apply, and the configuration is permanent. [[lines 102-118](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L102-L118)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#enable-in-the-console-standard-baa)]
* Feature eligibility tables now include EFS ZDR and explain how "No" features are handled under each arrangement. [[lines 171-185](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L171-L185)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#feature-eligibility)]

#### [manage-claude/enterprise-frontier-safeguards/external-storage](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage)]

* New "Authenticate your requests" section covering OAuth tokens with `org:admin`, personal and service account keys, and Admin API key limits, with cURL, CLI and SDK variants. [[line 1069](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md?plain=1#L1069)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage#authenticate-your-requests)]
* New attach errors `storage_not_attachable` and `storage_profile_mismatch`. A new workspace may return a 503 `storage_not_ready`. [[lines 852-881](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md?plain=1#L852-L881)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage#attach-your-bucket-to-a-workspace)]
* The bucket setup now registers the bucket through the Admin API. [[line 1047](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/manage-claude/enterprise-frontier-safeguards/external-storage.md?plain=1#L1047)] [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/external-storage#set-up-customer-owned-storage-on-google-cloud-storage)]

#### [api/beta (Managed Agents/sessions SDK reference)](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/api/beta.md) [[Source](https://platform.claude.com/docs/en/api/beta)]

* The beta reference pages (`beta`, `beta/sessions`, `beta/messages` and their CLI and per-language variants) were trimmed. Several hundred lines of content were removed from each.

#### [models/sonnet-5-5/migration-guide](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/models/sonnet-5-5/migration-guide.md) [[Source](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide)]

* The Java effort example was simplified: the wrapper `main()` and unneeded import were removed. [[line 149](https://github.com/gpambrozio/ClaudeDocs/blob/3b47dcd6080dd743478e38af7ae7110c0a8ae7a5/docs-md/api/models/sonnet-5-5/migration-guide.md?plain=1#L149)] [[Source](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#send-a-request-to-claude-sonnet-55)]
