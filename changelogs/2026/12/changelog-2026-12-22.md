# [Claude docs changes for December 22nd, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/5d2b338b946ca7303b61498babf306e9d824cd4a) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/5d2b338b946ca7303b61498babf306e9d824cd4a)]

## Executive Summary
- The Claude Tag API docs (beta, Claude Enterprise) were split from one giant page into 14 focused pages covering settings, Bundles, Terraform, audit, read-only mode, and rules and limits.
- Claude Opus 5.6 gets fast mode on Claude Models on Google Cloud (Anthropic managed) at $8 / $40 per MTok. The API reference also adds `claude-opus-5-6` and `claude-sonnet-5-6` model IDs, a `"titles"` thinking display mode, and a `schema_enforcement_failed` stop reason.
- Claude Code adds `/big-bets`, a cloud session that searches your repository for the highest-value work, and `Shift+Up` / `Shift+Down` shortcuts that change the effort level.
- `/goal` now ends cleanly at a limit written into its condition, such as "stop after 20 turns". A new `sandbox.filesystem.ask` setting lists paths to approve before sandboxed commands use them.
- The self-hosted Managed Agents docs add Kubernetes guidance (cluster DNS, startup checks, GKE upgrade migration to `v1beta1`). Claude Code projects can now message each other.

## New Claude Code versions

### [2.1.355](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/versions/2.1.355.md)

No notable changes; the release notes only mention bug fixes and reliability improvements.

-----

## Claude Code changes

### New Documents

No new documents.

### Changed documents

#### [agent-sdk/typescript](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/agent-sdk/typescript.md) [[Source](https://code.claude.com/docs/en/agent-sdk/typescript)]

* New alpha functions (SDK v0.3.354+): `copyTranscriptForFork()`, `copySubagentsForFork()`, `loadRemoteControlHost()`, and `readUsageStats()`. [[line 553](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L553)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#alpha-functions-for-session-forks-remote-control-and-usage-stats)]
* MCP server configs gain `timeout` and `alwaysLoad` options. [[line 1546](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L1546)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#mcpstdioserverconfig)]
* `SessionStart` hook input gains prompt-cache fields (`seconds_since_last_response`, `context_tokens`, `prompt_cache_likely_expired`, `estimated_cache_write_usd`). [[line 2937](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L2937)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#sessionstarthookinput)]
* Clarified which user turns `--replay-user-messages` replays. [[line 1920](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L1920)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#sdkusermessagereplay)]

#### [claude-code-on-the-web](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/claude-code-on-the-web.md) [[Source](https://code.claude.com/docs/en/claude-code-on-the-web)]

* New section on `/big-bets`: it starts an auto-mode cloud session (about an hour) that finds the work that could make or save the most money, and publishes the results as an artifact. It is in public beta and rolling out gradually, and Owners can toggle it for Team and Enterprise. [[line 446](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L446)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#find-high-value-work-with-big-bets)]
* Clarified `/config` behavior in cloud sessions, and where to commit plugin-suggestion deny rules. [[line 338](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L338)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#manage-context)]

#### [claude-projects](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/claude-projects.md) [[Source](https://code.claude.com/docs/en/claude-projects)]

* New "Message another project" section: Claude in one project can message another project (Pro, Max, and Ultra), with Allow once, Always allow, and Deny prompts, and a way to stop it. [[line 347](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/claude-projects.md?plain=1#L347)] [[Source](https://code.claude.com/docs/en/claude-projects#message-another-project)]
* Local threads now run through Remote Control. [[line 313](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/claude-projects.md?plain=1#L313)] [[Source](https://code.claude.com/docs/en/claude-projects#run-a-thread-on-your-own-computer)]

#### [cloud-environments](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/cloud-environments.md) [[Source](https://code.claude.com/docs/en/cloud-environments)]

* Claude Tag channels can use a shared environment to get a toolchain that isn't pre-installed. [[line 258](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/cloud-environments.md?plain=1#L258)] [[Source](https://code.claude.com/docs/en/cloud-environments#set-the-environment-a-claude-tag-channel-uses)]
* Refined which repo hooks, permission rules, and `.mcp.json` servers load, and which SessionStart hooks run in each environment. [[line 463](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/cloud-environments.md?plain=1#L463)] [[Source](https://code.claude.com/docs/en/cloud-environments#what-carries-over-from-your-setup)]

#### [commands](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/commands.md) [[Source](https://code.claude.com/docs/en/commands)]

* Added `/big-bets [area or idea]`. [[line 84](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/commands.md?plain=1#L84)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]
* `/desktop` no longer requires a Claude subscription. [[line 109](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/commands.md?plain=1#L109)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* How to bring back a hidden **Runs on** menu. [[line 74](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/desktop.md?plain=1#L74)] [[Source](https://code.claude.com/docs/en/desktop#start-a-session-from-a-centered-prompt-box)]
* Background computer use now also works on Windows with Pro, Max, or Ultra. [[line 463](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/desktop.md?plain=1#L463)] [[Source](https://code.claude.com/docs/en/desktop#let-claude-use-your-computer)]
* Claude might ask for approval on financial, high-risk, and internal company sites even in Auto and Bypass permissions modes. [[line 241](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/desktop.md?plain=1#L241)] [[Source](https://code.claude.com/docs/en/desktop#approve-claudes-actions-on-a-site)]
* Where to set **Worktree** under the centered prompt box layout. [[line 566](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/desktop.md?plain=1#L566)] [[Source](https://code.claude.com/docs/en/desktop#run-a-session-in-its-own-worktree)]

#### [desktop-ssh-admin](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/desktop-ssh-admin.md) [[Source](https://code.claude.com/docs/en/desktop-ssh-admin)]

* New section: to record file access, audit on the remote machine (for example `auditd`), because the SFTP log misses files that bypass SFTP. [[line 287](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/desktop-ssh-admin.md?plain=1#L287)] [[Source](https://code.claude.com/docs/en/desktop-ssh-admin#record-which-files-a-session-reads-or-writes)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* New `CLAUDE_AX_ANNOUNCEMENT_HOLD_MS` for screen reader mode after approving a plan. [[line 207](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/env-vars.md?plain=1#L207)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* New `CLAUDE_CODE_EMIT_STARTUP_TIMING` adds per-phase startup durations to the first `init` message. [[line 319](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/env-vars.md?plain=1#L319)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* With feature-flag fetching off, the effort shortcuts and `/big-bets` are unavailable. [[line 651](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/env-vars.md?plain=1#L651)] [[Source](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* New error entries: `/big-bets` availability and plan errors, "This model can't read images", "The last attempt reached the limit while still thinking", MCP sign-in unavailable, untrusted-folder agent errors, and Remote Control sign-in failures. [[line 419](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/errors.md?plain=1#L419)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]

#### [github-enterprise-server](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/github-enterprise-server.md) [[Source](https://code.claude.com/docs/en/github-enterprise-server)]

* Existing GitHub Apps missing permissions or events can be updated in the app's settings, and installation owners then approve them. [[line 89](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/github-enterprise-server.md?plain=1#L89)] [[Source](https://code.claude.com/docs/en/github-enterprise-server#update-an-existing-app)]
* Self-hosted environments clone from inside your network by default. [[line 101](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/github-enterprise-server.md?plain=1#L101)] [[Source](https://code.claude.com/docs/en/github-enterprise-server#network-requirements)]
* Requirements for adding a GHES plugin marketplace from claude.ai organization settings: the Owner role or a custom role with Libraries "Can manage", your own connected GitHub Enterprise account, and the app installed on the repository. [[line 138](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/github-enterprise-server.md?plain=1#L138)] [[Source](https://code.claude.com/docs/en/github-enterprise-server#plugin-marketplaces-on-ghes)]

#### [goal](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/goal.md) [[Source](https://code.claude.com/docs/en/goal)]

* New section: "Goal ended by its own stop rule" appears when a goal hits a limit in its condition (for example "stop after 20 turns"). The work may be unfinished, so set the goal again with a new limit to continue. [[line 143](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/goal.md?plain=1#L143)] [[Source](https://code.claude.com/docs/en/goal#when-a-goal-ends-at-a-limit-in-its-condition)]
* The status now shows how a goal ended, its duration, turns, and output tokens. [[line 96](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/goal.md?plain=1#L96)] [[Source](https://code.claude.com/docs/en/goal#check-status)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* Reworked the first example so the `chmod +x` step is a separate step, and restructured the `Bash|PowerShell` guidance as a per-tool list. [[line 107](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/hooks.md?plain=1#L107)] [[Source](https://code.claude.com/docs/en/hooks#how-a-hook-resolves)]
* Matcher evaluation rules rewritten with separate exact-string and regex examples. [[line 323](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/hooks.md?plain=1#L323)] [[Source](https://code.claude.com/docs/en/hooks#matcher-patterns)]
* The Monitor-matching rules are now a table showing when `allow` and `updatedInput` apply. [[line 453](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/hooks.md?plain=1#L453)] [[Source](https://code.claude.com/docs/en/hooks#match-monitor-commands)]
* Hook timeout defaults now listed per hook type. [[line 992](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/hooks.md?plain=1#L992)] [[Source](https://code.claude.com/docs/en/hooks#timeouts)]
* Added tmux/screen guidance for OSC sequences. [[line 1256](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/hooks.md?plain=1#L1256)] [[Source](https://code.claude.com/docs/en/hooks#get-terminal-notifications-inside-tmux-or-gnu-screen)]

#### [keybindings](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/keybindings.md) [[Source](https://code.claude.com/docs/en/keybindings)]

* New Chat actions `chat:increaseEffort` (Shift+Up, Ctrl+X =) and `chat:decreaseEffort` (Shift+Down, Ctrl+X -). [[lines 129-130](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/keybindings.md?plain=1#L129-L130)] [[Source](https://code.claude.com/docs/en/keybindings#chat-actions)]

#### [llm-gateway-rollout](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/llm-gateway-rollout.md) [[Source](https://code.claude.com/docs/en/llm-gateway-rollout)]

* Sign-in setup is now five steps, with a separate "Choose who can sign in" step. [[line 222](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/llm-gateway-rollout.md?plain=1#L222)] [[Source](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)]
* Use a separate client registration from Claude Desktop, and have the gateway check each token's signature, issuer, expiry, and audience. [[line 235](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/llm-gateway-rollout.md?plain=1#L235)] [[Source](https://code.claude.com/docs/en/llm-gateway-rollout#set-up-sign-in-with-company-accounts)]
* Server-managed settings can take precedence over the managed settings file. [[line 200](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/llm-gateway-rollout.md?plain=1#L200)] [[Source](https://code.claude.com/docs/en/llm-gateway-rollout#distribute-through-managed-settings)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* New section on changing the effort level with `Shift+Up` / `Shift+Down` or `Ctrl+X =` / `Ctrl+X -`. It covers version requirements per connection type, the prompt-cache cost of changing effort, how to unbind, and a troubleshooting section for terminals that don't pass the keys. [[line 881](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/model-config.md?plain=1#L881)] [[Source](https://code.claude.com/docs/en/model-config#change-the-effort-level-with-keyboard-shortcuts)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* New section: in auto mode, Claude can use a connector tool without asking even when it's set to **Needs approval**, with a way to have Claude ask first. [[line 595](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/permission-modes.md?plain=1#L595)] [[Source](https://code.claude.com/docs/en/permission-modes#have-claude-ask-before-using-a-connector-tool)]

#### [pr-steward-setup](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/pr-steward-setup.md) [[Source](https://code.claude.com/docs/en/pr-steward-setup)]

* New section on the **Skip reviews of Steward's own pushes** switch (organization or per repository). It warns that skipped commits can merge unreviewed, lists reviews that can still run, and explains how Claude Approvals responds to a skipped review. [[line 273](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/pr-steward-setup.md?plain=1#L273)] [[Source](https://code.claude.com/docs/en/pr-steward-setup#skip-code-review-on-pr-stewards-pushes)]

#### [sandbox-admin-config](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/sandbox-admin-config.md) [[Source](https://code.claude.com/docs/en/sandbox-admin-config)]

* Developers can add `filesystem.ask` entries on top of managed ones. [[line 144](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/sandbox-admin-config.md?plain=1#L144)] [[Source](https://code.claude.com/docs/en/sandbox-admin-config#limit-which-sandbox-settings-developers-can-change)]

#### [self-hosted-environments-deploy](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/self-hosted-environments-deploy.md) [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy)]

* Runner clone reuse: a clone or fetch that takes over 30 minutes now fails the session start. Described which per-session directories persist. [[line 772](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/self-hosted-environments-deploy.md?plain=1#L772)] [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy#reuse-a-pre-warmed-checkout)]
* Pinning a runner version must support every model in use, such as v2.1.354 or later for the 5.6 models. [[line 812](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/self-hosted-environments-deploy.md?plain=1#L812)] [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy#pin-the-version)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* New `sandbox.filesystem.ask` setting lists paths to approve before sandboxed commands use them. [[line 220](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/settings-reference.md?plain=1#L220)] [[Source](https://code.claude.com/docs/en/settings-reference#settings-index)]
* `allowManagedPermissionRulesOnly` is described differently: it now "limits which permission rules apply" instead of making managed settings the only source. It warns that a developer's `Edit` and `WebFetch(domain:...)` allow rules can still widen sandbox access. [[line 848](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/settings-reference.md?plain=1#L848)] [[Source](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly)]
* Read and Edit deny rules aren't a complete block, since other commands can still reach matching files. [[line 1038](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/settings-reference.md?plain=1#L1038)] [[Source](https://code.claude.com/docs/en/settings-reference#permissionsdeny)]

#### [cli-reference](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/cli-reference.md) [[Source](https://code.claude.com/docs/en/cli-reference)]

* `--desktop` no longer requires a subscription to open Desktop; only `--continue` / `--resume` need one. [[line 99](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/claude-code/cli-reference.md?plain=1#L99)] [[Source](https://code.claude.com/docs/en/cli-reference#cli-flags)]

-----

## API changes

### New Documents

#### [claude-tag-api/activity-feed-events](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/activity-feed-events.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/activity-feed-events)]

Reference for the Claude Tag activity feed events. The Claude Tag API is in beta and only for Claude Enterprise organizations.

#### [claude-tag-api/audit](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/audit.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/audit)]

How to audit Claude Tag settings changes.

#### [claude-tag-api/bundle-rules-and-limits](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/bundle-rules-and-limits.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/bundle-rules-and-limits)]

Rules and limits for Bundle endpoints.

#### [claude-tag-api/bundles](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/bundles.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/bundles)]

How to list, create, and update Claude Tag Bundles (named sets of tool access) and attach them to channels or workspaces.

#### [claude-tag-api/channel-rules](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/channel-rules.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/channel-rules)]

Rules for channel settings endpoints.

#### [claude-tag-api/read-only-mode](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/read-only-mode.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/read-only-mode)]

How to turn on read-only mode for Claude Tag. Details are in [read-only-mode-rules](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/read-only-mode-rules.md).

#### [claude-tag-api/remove-a-channel](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/remove-a-channel.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/remove-a-channel)]

How to remove a channel from Claude Tag.

#### [claude-tag-api/rules-and-limits](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/rules-and-limits.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/rules-and-limits)]

General rules and limits, including which tasks stay in claude.ai, such as connecting a Slack workspace.

#### [claude-tag-api/setting-values](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/setting-values.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/setting-values)]

Allowed setting values and the inheritance rules between Slack defaults, workspaces, and channels.

#### [claude-tag-api/settings](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/settings.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/settings)]

How to change or clear settings for channels and workspaces, turn Claude on only in approved channels, and sync settings from version control.

#### [claude-tag-api/terraform](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/terraform.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/terraform)]

How to manage Claude Tag with Terraform. Details are in [terraform-rules](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/terraform-rules.md).

#### [claude-tag-api/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/troubleshooting)]

Troubleshooting guide for Claude Tag API errors.

### Changed documents

#### [about-claude/pricing](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/about-claude/pricing.md) [[Source](https://platform.claude.com/docs/en/about-claude/pricing)]

* Added fast mode pricing for Claude Opus 5.6 ($8 / $40 per MTok), which applies on Claude Models on Google Cloud (Anthropic managed). [[line 182](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/about-claude/pricing.md?plain=1#L182)] [[Source](https://platform.claude.com/docs/en/about-claude/pricing#fast-mode-pricing)]
* The tool-use system prompt overhead for Opus 5.6 and Sonnet 5.6 is now 285 tokens (was 287). [[line 255](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/about-claude/pricing.md?plain=1#L255)] [[Source](https://platform.claude.com/docs/en/about-claude/pricing#tool-use-pricing)]

#### [build-with-claude/fast-mode](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/build-with-claude/fast-mode.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/fast-mode)]

* Fast mode for Claude Opus 5.6 is now available on Claude Models on Google Cloud (Anthropic managed) as well as Google managed, in the Messages API and Managed Agents. [[line 36](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/build-with-claude/fast-mode.md?plain=1#L36)] [[Source](https://platform.claude.com/docs/en/build-with-claude/fast-mode#fast-mode)]

#### [build-with-claude/compaction-background](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/build-with-claude/compaction-background.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/compaction-background)]

* Background compaction is now in beta on Amazon Bedrock (`bedrock-runtime`) through InvokeModel. The same addition appears in the on-demand and keep-recent-turns compaction pages. [[line 32](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/build-with-claude/compaction-background.md?plain=1#L32)] [[Source](https://platform.claude.com/docs/en/build-with-claude/compaction-background#set-this-near-your-real-input-budget-it-is-low-here-so-a-short-conversation-compacts)]

#### [build-with-claude/refusals-and-fallback](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/build-with-claude/refusals-and-fallback.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)]

* Documented the `frontier_llm` refusal category for requests that might speed up frontier AI development. [[line 332](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/build-with-claude/refusals-and-fallback.md?plain=1#L332)] [[Source](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback#considerations)]

#### [build-with-claude/thinking/reference/tool-use](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/build-with-claude/thinking/reference/tool-use.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/thinking/reference/tool-use)]

* Forced tool use guidance now refers to "models that don't support forced tool use" instead of listing models. The list of models that always show reasoning between tool calls is regrouped by family. [[line 116](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/build-with-claude/thinking/reference/tool-use.md?plain=1#L116)] [[Source](https://platform.claude.com/docs/en/build-with-claude/thinking/reference/tool-use#tool-choice)]

#### [api/beta/messages (and SDK variants for cli, go, java, csharp, python, ruby)](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/api/beta/messages.md) [[Source](https://platform.claude.com/docs/en/api/beta/messages)]

* Model ID lists add `claude-opus-5-6` and `claude-sonnet-5-6`.
* `thinking.display` gains a `"titles"` value, gated by the `thinking-display-titles-2026-12-01` beta.
* `stop_reason` gains `schema_enforcement_failed`: the output didn't match the output format or strict tool schema, so discard the response and don't run its tool calls. The stop reason descriptions were also reworded, and `stop_reason` is now null only in the streaming `message_start` event.
* The same changes appear in `api/beta`, the non-beta `messages` pages, `sessions`, and batches pages.

#### [manage-claude/academy-enrollments](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/academy-enrollments.md) [[Source](https://platform.claude.com/docs/en/manage-claude/academy-enrollments)]

* Added CLI (`ant`) and SDK examples (Python, TypeScript, C#, and more) for listing enrollments, plus a note to use the latest SDK or CLI. [[line 47](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/academy-enrollments.md?plain=1#L47)] [[Source](https://platform.claude.com/docs/en/manage-claude/academy-enrollments#list-enrollments)]

#### [manage-claude/claude-tag-api](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api)]

* Reduced from a roughly 3,000-line reference to an overview. It covers when to use the API, the three settings levels (Slack defaults, workspace, channel), how Bundles attach, and prerequisites. Details moved to the new `claude-tag-api/` pages. [[line 1](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-api.md?plain=1#L1)] [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api#automatically-fetches-more-pages-as-needed)]

#### [manage-claude/claude-tag-bundle-plugins](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-bundle-plugins.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-plugins)]

* Rewritten to read, add, and remove the plugins a Bundle loads, or stop a plugin from loading in Slack. [[line 6](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-bundle-plugins.md?plain=1#L6)] [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-bundle-plugins#claude-tag-bundle-plugins)]
* [claude-tag-bundle-repositories](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/claude-tag-bundle-repositories.md) was condensed and reorganized in the same way.

#### [manage-claude/inference-hooks-endpoint](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/inference-hooks-endpoint.md) [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint)]

* Request `source` now includes a `client` field (`mobile`, `desktop`, `web`, `cli`, `ide`, or null/absent), with guidance on default policy and handling unknown values. Both `source` fields are advisory, not a trust boundary. [[line 270](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/inference-hooks-endpoint.md?plain=1#L270)] [[Source](https://platform.claude.com/docs/en/manage-claude/inference-hooks-endpoint#source-values)]

#### [manage-claude/compliance-api-access](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/compliance-api-access.md) [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-api-access)]

* Expanded key guidance: a Console Admin API key reaches only part of the Compliance API, with a "Which key do you need?" comparison. [[line 1](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/manage-claude/compliance-api-access.md?plain=1#L1)] [[Source](https://platform.claude.com/docs/en/manage-claude/compliance-api-access#compliance-api-access)]

#### [managed-agents/self-hosted/kubernetes](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/managed-agents/self-hosted/kubernetes.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/kubernetes)]

* New sections: keep sandboxes off cluster DNS, startup checks (and running them yourself), turning off LocalDNS on AKS, migrating sandboxes for a GKE upgrade (who needs to migrate, holding automatic upgrades, moving to `v1beta1`, admission policies that refuse Secret edits, recovering a cluster that upgraded first). [[line 1](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/managed-agents/self-hosted/kubernetes.md?plain=1#L1)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/kubernetes#kubernetes)]

#### [managed-agents/self-hosted/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/managed-agents/self-hosted/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/troubleshooting)]

* About 125 lines of new troubleshooting content. The configuration-reference, agent-identity, inference-provider, roll-back, and upgrade self-hosted pages were also updated.

#### [models/opus-5-5/overview](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/models/opus-5-5/overview.md) [[Source](https://platform.claude.com/docs/en/models/opus-5-5/overview)]

* Trimmed the overview, and the migration link now points to the "Migrating from Claude Opus 5.5" section. [[line 11](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/models/opus-5-5/overview.md?plain=1#L11)] [[Source](https://platform.claude.com/docs/en/models/opus-5-5/overview#overview)]

#### [release-notes/overview](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/release-notes/overview.md) [[Source](https://platform.claude.com/docs/en/release-notes/overview)]

* New entry: fast mode launched for Claude Opus 5.6 on Claude Models on Google Cloud (Anthropic managed), enabled with `speed: "fast"` at premium pricing. [[line 25](https://github.com/gpambrozio/ClaudeDocs/blob/5d2b338b946ca7303b61498babf306e9d824cd4a/docs-md/api/release-notes/overview.md?plain=1#L25)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#december-21-2026)]
