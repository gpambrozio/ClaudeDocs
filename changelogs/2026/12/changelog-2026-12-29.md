# [Claude docs changes for December 29th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/b5ffed85e9108e9005f6905da61a57a6361f06fc) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/b5ffed85e9108e9005f6905da61a57a6361f06fc)]

## Executive Summary
- Plugin install instructions were simplified across many docs: pick **Install for you (user scope)** in the panel, wait for `Plugin is now active.`, and search the new Troubleshoot plugins page for errors.
- The Python Agent SDK gained a `client_app` option and new hook fields (`prompt_id`, `effort`, `duration_ms`, `last_assistant_message`, and others). The `can_use_tool` dummy-hook workaround is no longer needed from SDK 0.2.140.
- Cloud environments docs add a fix for Go modules that fail to download under Limited network access. They also clarify when environment variable changes apply, and which API calls are blocked with other organizations' keys.
- The Claude Approvals policy docs were reorganized, with clearer `advisory` billing and a new section on what can still count after a push.
- Transcript retention docs now separate Claude Desktop Code tab retention from Cowork retention.

## New Claude Code versions

No new Claude Code versions today.

-----

## Claude Code changes

### Changed documents

#### [agent-sdk/python](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/agent-sdk/python.md) [[Source](https://code.claude.com/docs/en/agent-sdk/python)]

* New `client_app` option in `ClaudeAgentOptions` sets your app's identifier in the User-Agent header (requires SDK 0.2.181 or later). [[line 921](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/agent-sdk/python.md?plain=1#L921)] [[Source](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions)]
* Hook inputs gained `prompt_id` and `effort` on all hooks, and `duration_ms` on PostToolUse and PostToolUseFailure. [[lines 2200-2288](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/agent-sdk/python.md?plain=1#L2200-L2288)] [[Source](https://code.claude.com/docs/en/agent-sdk/python#basehookinput)]
* Stop and SubagentStop hook inputs gained `last_assistant_message`, `background_tasks`, and `session_crons`. [[lines 2315-2351](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/agent-sdk/python.md?plain=1#L2315-L2351)] [[Source](https://code.claude.com/docs/en/agent-sdk/python#stophookinput)]
* New hook outputs: `sessionTitle` and `suppressOriginalPrompt` for UserPromptSubmit, plus `additionalContext` for Stop and SubagentStop. [[lines 2488-2519](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/agent-sdk/python.md?plain=1#L2488-L2519)] [[Source](https://code.claude.com/docs/en/agent-sdk/python#hookspecificoutput)]
* The `can_use_tool` example no longer needs the dummy PreToolUse hook; it is only needed before SDK 0.2.140. [[line 3754](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/agent-sdk/python.md?plain=1#L3754)] [[Source](https://code.claude.com/docs/en/agent-sdk/python#permissions-fallback-for-unsandboxed-commands)]

#### [agent-sdk/user-input](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/agent-sdk/user-input.md) [[Source](https://code.claude.com/docs/en/agent-sdk/user-input)]

* Removed the required dummy-hook workaround for `can_use_tool` in the Python examples; it is only needed before SDK 0.2.140. [[line 138](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/agent-sdk/user-input.md?plain=1#L138)] [[Source](https://code.claude.com/docs/en/agent-sdk/user-input#handle-tool-approval-requests)]

#### [approvals-classifiers](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/approvals-classifiers.md) [[Source](https://code.claude.com/docs/en/approvals-classifiers)]

* Clarified that naming a model family means the classifier's model, cost, and answers can change with no pull request. [[line 179](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/approvals-classifiers.md?plain=1#L179)] [[Source](https://code.claude.com/docs/en/approvals-classifiers#classifier-definition-file-keys)]
* Reworded how the `findings` lists choose who can turn `fail` into `pass` by closing Important findings. [[line 97](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/approvals-classifiers.md?plain=1#L97)] [[Source](https://code.claude.com/docs/en/approvals-classifiers#claudecode_review)]

#### [approvals-policy](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/approvals-policy.md) [[Source](https://code.claude.com/docs/en/approvals-policy)]

* New section "What can still count after a push": approvals and answers can persist without `reuse` when the push changes only unmatched files, or when the diff returns to the version that was approved. [[lines 291-297](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/approvals-policy.md?plain=1#L291-L297)] [[Source](https://code.claude.com/docs/en/approvals-policy#what-can-still-count-after-a-push)]
* `reuse` now covers people's approvals and earlier classifier answers, including classifiers listed under `advisory`. `reuse: unset` removes the value in an override. [[lines 274-278](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/approvals-policy.md?plain=1#L274-L278)] [[Source](https://code.claude.com/docs/en/approvals-policy#reuse)]
* `advisory` billing was spelled out: each `repo/` classifier run is billed, and `claude/code_review` can be billed per push even if Code Review is off. [[lines 245-257](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/approvals-policy.md?plain=1#L245-L257)] [[Source](https://code.claude.com/docs/en/approvals-policy#advisory)]
* "Rules for the whole file" became "Policy file syntax", and the `@name` local and `use` key rules were restructured into lists. [[lines 353-360](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/approvals-policy.md?plain=1#L353-L360)] [[Source](https://code.claude.com/docs/en/approvals-policy#locals-and-use)]

#### [channels](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/channels.md) [[Source](https://code.claude.com/docs/en/channels)]

* Plugin install steps now use the **Install for you (user scope)** panel option, and install errors point to Troubleshoot plugins. [[line 55](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/channels.md?plain=1#L55)] [[Source](https://code.claude.com/docs/en/channels#supported-channels)]
* Telegram and Discord setup adds a step to reconnect the plugin's MCP server with `/mcp reconnect plugin:<name>:<name>` after restarting with the channel flag. [[lines 77-84](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/channels.md?plain=1#L77-L84)] [[Source](https://code.claude.com/docs/en/channels#supported-channels)]

#### [claude-code-on-the-web](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/claude-code-on-the-web.md) [[Source](https://code.claude.com/docs/en/claude-code-on-the-web)]

* New troubleshooting entry for the `Sign in again to load this session` prompt after connecting your computer to a cloud session. The workaround is to push your work and start a new session from the branch. [[lines 541-549](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L541-L549)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#sign-in-again-to-load-this-session-in-a-cloud-session)]

#### [claude-directory](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/claude-directory.md) [[Source](https://code.claude.com/docs/en/claude-directory)]

* Transcript retention is split into "Code tab transcript retention" and "Cowork transcript retention". Claude Code doesn't delete closed local Cowork transcripts, and managed `cleanupPeriodDays` or HIPAA overrides any Code tab limit. [[lines 365-377](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/claude-directory.md?plain=1#L365-L377)] [[Source](https://code.claude.com/docs/en/claude-directory#code-tab-transcript-retention)]

#### [claude-security](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/claude-security.md) [[Source](https://code.claude.com/docs/en/claude-security)]

* Simplified plugin install instructions, which now point to Troubleshoot plugins for errors. [[line 61](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/claude-security.md?plain=1#L61)] [[Source](https://code.claude.com/docs/en/claude-security#install-the-plugin)]

#### [cloud-environments](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/cloud-environments.md) [[Source](https://code.claude.com/docs/en/cloud-environments)]

* New section "Fix a Go module that fails to download" under Limited network access. Add the module's host to Allowed domains and to `GOPRIVATE` in the setup script. [[lines 427-445](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/cloud-environments.md?plain=1#L427-L445)] [[Source](https://code.claude.com/docs/en/cloud-environments#allow-api-keys-from-other-organizations)]
* Environment variable edits only reach existing sessions after the VM is restored or rebuilt. To use a new value immediately, start a new session or set it on the command. [[lines 115-122](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/cloud-environments.md?plain=1#L115-L122)] [[Source](https://code.claude.com/docs/en/cloud-environments#set-environment-variables)]
* The calls blocked with other organizations' credentials include Messages, Files, Managed Agents, and scheduled task triggers. Guidance on moving the program was clarified. [[lines 385-405](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/cloud-environments.md?plain=1#L385-L405)] [[Source](https://code.claude.com/docs/en/cloud-environments#fix-blocked-claude-api-calls)]
* The Add secret procedure became numbered steps. Telemetry export now points to a section on OpenTelemetry collector credentials. [[lines 172-182](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/cloud-environments.md?plain=1#L172-L182)] [[Source](https://code.claude.com/docs/en/cloud-environments#add-a-secret-with-the-admin-or-user-role)]

#### [desktop-ios-simulator](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/desktop-ios-simulator.md) [[Source](https://code.claude.com/docs/en/desktop-ios-simulator)]

* Rewrote the "required sandbox" section. The simulator tools are only off when both `sandbox.enabled: true` and `sandbox.allowUnsandboxedCommands: false` are set in managed settings. Set `allowMobileSimulatorToolsOutsideSandbox` in each place where you set both. [[lines 205-215](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/desktop-ios-simulator.md?plain=1#L205-L215)] [[Source](https://code.claude.com/docs/en/desktop-ios-simulator#keep-simulator-tools-on-with-a-required-sandbox)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* Updated the mcp-server-dev plugin install steps and added a note to run the plugin's build skill. [[lines 50-64](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/mcp.md?plain=1#L50-L64)] [[Source](https://code.claude.com/docs/en/mcp#find-and-build-mcp-servers)]

#### [network-config](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/network-config.md) [[Source](https://code.claude.com/docs/en/network-config)]

* Added a pointer to the P-384 test, for checking that your proxy or gateway works with Anthropic's TLS certificates. [[line 31](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/network-config.md?plain=1#L31)] [[Source](https://code.claude.com/docs/en/network-config#proxy-configuration)]

#### [plugins/code-intelligence](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/plugins/code-intelligence.md) [[Source](https://code.claude.com/docs/en/plugins/code-intelligence)]

* Updated the install steps to the **Install for you (user scope)** flow. [[line 63](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/plugins/code-intelligence.md?plain=1#L63)] [[Source](https://code.claude.com/docs/en/plugins/code-intelligence#install-a-code-intelligence-plugin)]

#### [security-guidance](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/security-guidance.md) [[Source](https://code.claude.com/docs/en/security-guidance)]

* Updated the install flow and consolidated the error handling into Troubleshoot plugins. [[line 34](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/security-guidance.md?plain=1#L34)] [[Source](https://code.claude.com/docs/en/security-guidance#install-the-plugin)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* `desktopSessionCleanupPeriodDays` now applies to Claude Desktop's Code tab transcripts, not Cowork. [[line 6087](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/settings-reference.md?plain=1#L6087)] [[Source](https://code.claude.com/docs/en/settings-reference#desktopsessioncleanupperioddays)]
* The simulator tools "can be off" under a required sandbox, and `allowMobileSimulatorToolsOutsideSandbox` no longer says the string `"true"` is ignored. [[lines 5895-5896](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/settings-reference.md?plain=1#L5895-L5896)] [[Source](https://code.claude.com/docs/en/settings-reference#allowmobilesimulatortoolsoutsidesandbox)]

#### [statusline](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/statusline.md) [[Source](https://code.claude.com/docs/en/statusline)]

* The git cache examples now use the platform temp directory (`tempfile.gettempdir()` and `os.tmpdir()`) instead of a hardcoded `/tmp`, which makes them work on Windows. [[line 982](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/statusline.md?plain=1#L982)] [[Source](https://code.claude.com/docs/en/statusline#cache-expensive-operations)]

#### [vs-code-guide](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/vs-code-guide.md) [[Source](https://code.claude.com/docs/en/vs-code-guide)]

* Permission rules section restructured. Use `ask` rules to prompt before Claude reads your terminal and `deny` rules to turn a tool off. [[lines 109-122](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/vs-code-guide.md?plain=1#L109-L122)] [[Source](https://code.claude.com/docs/en/vs-code-guide#have-claude-ask-first-or-turn-off-terminal-and-tab-access)]
* The warning about leaving edit diffs open and unsaved is now a callout. [[line 207](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/vs-code-guide.md?plain=1#L207)] [[Source](https://code.claude.com/docs/en/vs-code-guide#review-a-proposed-edit)]
* Session management lists **Restore** as its own action and gives the delete steps (right-click a session that isn't open). [[lines 285-291](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/vs-code-guide.md?plain=1#L285-L291)] [[Source](https://code.claude.com/docs/en/vs-code-guide#rename-archive-or-delete-a-session)]
* The MCP setup steps were condensed. [[line 330](https://github.com/gpambrozio/ClaudeDocs/blob/b5ffed85e9108e9005f6905da61a57a6361f06fc/docs-md/claude-code/vs-code-guide.md?plain=1#L330)] [[Source](https://code.claude.com/docs/en/vs-code-guide#connect-to-external-tools-with-mcp)]

-----

## API changes

No API documentation changes today.
