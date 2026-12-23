# [Claude docs changes for December 23rd, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/b79c1546a99024c6476ed58f11bac4c7532938df) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/b79c1546a99024c6476ed58f11bac4c7532938df)]

## Executive Summary
- New beta **Resumable Messages** docs: a long response that stops at `max_tokens`, the server timeout, or `pause_turn` can return a resumption token. A later request can send the token to continue the same turn.
- Claude Code now documents **MCP tool parameter deny/ask rules** (`mcp__server__tool(param:value)`, v2.1.352+) and **session archiving** in the `/resume` picker (`Ctrl+E` / `Ctrl+S`).
- The Claude Tag API gets new pages for managing **credentials** and **domain entries**, plus matching Activity Feed events.
- Structured outputs and strict tool use docs were reworked. They now cover a stop reason for output that doesn't match the schema on models later than Claude 5.5, a new earlier-models page, and streaming behavior.
- The API data retention page adds **HIPAA** guidance: org-level enforcement, a `400` error for ineligible features, and a note that controls can take up to an hour to apply.

## New Claude Code versions

### [2.1.356](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/versions/2.1.356.md)

#### Major bug fixes

* Bug fixes and reliability improvements only

### [2.1.357](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/versions/2.1.357.md)

#### Major bug fixes

* Bug fixes and reliability improvements only

-----

## Claude Code changes

### Changed documents

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* With feature-flag fetching off, you also can't archive a session from the session picker. [[line 659](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/env-vars.md?plain=1#L659)] [[Source](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Added new error entries to the index: `Prompt is too long · compacted` and its variants, `Every session you can continue here is archived`, `CLAUDE_CONFIG_DIR needs a full path`, and the MCP parentheses-rule error. [[lines 243-803](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/errors.md?plain=1#L243-L803)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* Documented the alternate `Login expired · Sign in again to continue` message. [[lines 1817-1827](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/errors.md?plain=1#L1817-L1827)] [[Source](https://code.claude.com/docs/en/errors#login-expired)]
* Image/document removal on refused requests is stated as available from v2.1.290. [[line 2976](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/errors.md?plain=1#L2976)] [[Source](https://code.claude.com/docs/en/errors#request-rejected-as-unprocessable-by-the-model)]
* Removed the statement that Claude Code automatically repeats an MCP call once when the server marks the tool safe to repeat. [[line 5150](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/errors.md?plain=1#L5150)] [[Source](https://code.claude.com/docs/en/errors#mcp-server-connection-closed-before-the-tool-call-was-answered)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* Clarified that in auto mode, a hook that returns `updatedInput` without `permissionDecision` can be denied if server-side classifier review hasn't covered the changed input. [[lines 2260-2262](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/hooks.md?plain=1#L2260-L2262)] [[Source](https://code.claude.com/docs/en/hooks#pretooluse-updatedinput-in-auto-mode)]

#### [managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/managed-settings.md) [[Source](https://code.claude.com/docs/en/managed-settings)]

* Clarified that a `false` in a developer's user or local settings can turn the behavior off on their own machine. [[line 200](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/managed-settings.md?plain=1#L200)] [[Source](https://code.claude.com/docs/en/managed-settings#keys-read-from-every-admin-source)]

#### [mobile](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/mobile.md) [[Source](https://code.claude.com/docs/en/mobile)]

* `/plugin` is no longer listed as a local-only command. The doc cites only `/resume`. [[line 112](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/mobile.md?plain=1#L112)] [[Source](https://code.claude.com/docs/en/mobile#limitations)]

#### [permissions](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/permissions.md) [[Source](https://code.claude.com/docs/en/permissions)]

* Added a "Match a parameter on an MCP tool" section. Deny and ask rules of the form `mcp__<server>__<tool>(param:value)` work in settings files on v2.1.352 or later. It also covers case-insensitivity, list and object matching, and which rule forms are skipped. [[lines 165-188](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/permissions.md?plain=1#L165-L188)] [[Source](https://code.claude.com/docs/en/permissions#match-a-parameter-on-an-mcp-tool)]
* Reworked the built-in tool parameter-matching intro: values must be a string, number, or Boolean, and `*` wildcards work on most tools. [[lines 141-157](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/permissions.md?plain=1#L141-L157)] [[Source](https://code.claude.com/docs/en/permissions#match-by-input-parameter)]

#### [plugins/cli-reference](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/plugins/cli-reference.md) [[Source](https://code.claude.com/docs/en/plugins/cli-reference)]

* Simplified the description of `/plugin` in-session commands. It now points to `claude plugin` in the shell for subcommands such as `update`. [[lines 903-911](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/plugins/cli-reference.md?plain=1#L903-L911)] [[Source](https://code.claude.com/docs/en/plugins/cli-reference#plugin-in-a-session)]

#### [plugins/mods/interface](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/plugins/mods/interface.md) [[Source](https://code.claude.com/docs/en/plugins/mods/interface)]

* New section on tinting the title bar of a session window with a `bg-title-bar` hex color in a mod's colors. It needs Claude Desktop v19.28495.1 or later, and users can override it from the window options. [[lines 676-690](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/plugins/mods/interface.md?plain=1#L676-L690)] [[Source](https://code.claude.com/docs/en/plugins/mods/interface#color-the-title-bar-of-a-session-window)]

#### [plugins/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/plugins/troubleshooting.md) [[Source](https://code.claude.com/docs/en/plugins/troubleshooting)]

* Reworded where `/plugin` can't run: it is described as a command for a running Claude Code session, not only the terminal. [[lines 37-41](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/plugins/troubleshooting.md?plain=1#L37-L41)] [[Source](https://code.claude.com/docs/en/plugins/troubleshooting#find-where-plugin-runs)]

#### [remote-control](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/remote-control.md) [[Source](https://code.claude.com/docs/en/remote-control)]

* The local-only command list now cites `/resume` and `/claude-api`, no longer `/plugin`. [[line 412](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/remote-control.md?plain=1#L412)] [[Source](https://code.claude.com/docs/en/remote-control#limitations)]

#### [sandbox-setup](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/sandbox-setup.md) [[Source](https://code.claude.com/docs/en/sandbox-setup)]

* Explained when the **No sandbox** option can be missing: the admin set `allowManagedDomainsOnly` and the user enabled sandboxing in user settings. Removing `sandbox.enabled` from user settings brings it back. [[lines 145-151](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/sandbox-setup.md?plain=1#L145-L151)] [[Source](https://code.claude.com/docs/en/sandbox-setup#turn-off-sandboxing)]

#### [sessions](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/sessions.md) [[Source](https://code.claude.com/docs/en/sessions)]

* Added session archiving in the `/resume` picker. `Ctrl+E` archives or unarchives and `Ctrl+S` shows archived sessions. It appears only when the keyboard hints show these keys, and with feature-flag fetching on, `claude --continue` skips archived sessions. [[lines 220-238](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/sessions.md?plain=1#L220-L238)] [[Source](https://code.claude.com/docs/en/sessions#use-the-session-picker)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* Clarified how `false` values for the auto mode classifier setting resolve across managed, user, local, and cloud-session sources. [[lines 968-970](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/settings-reference.md?plain=1#L968-L970)] [[Source](https://code.claude.com/docs/en/settings-reference#useautomodeduringplan)]
* `dangerouslyDisableSandbox: false` is now described by source: it is ignored for user, `--settings`, and managed settings, and by default for project and local files too. [[line 1457](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/settings-reference.md?plain=1#L1457)] [[Source](https://code.claude.com/docs/en/settings-reference#sandboxallowunsandboxedcommands)]
* The `worktree` setting gains a `location` field, and its scope excludes `location`. [[lines 5024-5025](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/settings-reference.md?plain=1#L5024-L5025)] [[Source](https://code.claude.com/docs/en/settings-reference#worktree)]

#### [tools-reference](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/tools-reference.md) [[Source](https://code.claude.com/docs/en/tools-reference)]

* A tool's availability conditions now apply to the CLI. The VS Code extension panel is no longer listed as an unsupported surface. [[lines 325-331](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/tools-reference.md?plain=1#L325-L331)] [[Source](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior)]
* Clarified that some models can overwrite an unread file, but may still need to read files outside the working directories first. [[line 806](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/claude-code/tools-reference.md?plain=1#L806)] [[Source](https://code.claude.com/docs/en/tools-reference#write-tool-behavior)]

-----

## API changes

### New Documents

#### [build-with-claude/resumption](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/resumption.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/resumption)]

New beta guide for Resumable Messages (beta header `resumption-2026-10-08`). One assistant turn can span several requests. When a response stops at `max_tokens`, the server timeout, or `pause_turn`, the API can return a resumption token, and the client sends the complete blocks back with it to continue. It covers when to use the feature, supported models and platforms, and the flow.

#### [build-with-claude/resumption-pricing](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/resumption-pricing.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/resumption-pricing)]

Companion page on pricing and controlling spend for resumed turns.

#### [build-with-claude/resumption-refusals](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/resumption-refusals.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/resumption-refusals)]

Companion page on how refusals interact with Resumable Messages.

#### [build-with-claude/resumption-requests](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/resumption-requests.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/resumption-requests)]

Companion page on request parameters for resumable requests, including the server timeout.

#### [build-with-claude/resumption-responses](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/resumption-responses.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/resumption-responses)]

Companion page on response and stream event handling, including the resumption token and `incomplete` blocks.

#### [build-with-claude/resumption-special-cases](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/resumption-special-cases.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/resumption-special-cases)]

Companion page on special cases such as server tools and `pause_turn`.

#### [build-with-claude/resumption-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/resumption-troubleshooting.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/resumption-troubleshooting)]

Troubleshooting for missing tokens and failed or never-returning resuming requests.

#### [build-with-claude/structured-outputs/earlier-models](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/structured-outputs/earlier-models.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/earlier-models)]

New page on how responses, schema rules, complexity limits, and schema caching differ for structured outputs on Claude 5.5 and earlier models.

#### [manage-claude/claude-tag-api/credentials](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/credentials.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/credentials)]

Guide to adding, reading, updating, and deleting the credentials Claude uses to call outside services through a Claude Tag Bundle (beta, Enterprise only).

#### [manage-claude/claude-tag-api/credential-rules](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/credential-rules.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/credential-rules)]

Reference for credential endpoints, fields, and types. It covers limits and rules for hosts, paths, updates, and read-only credentials.

#### [manage-claude/claude-tag-api/domains](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/domains.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/domains)]

Guide to allowing or blocking Claude's requests to a host, and reading, updating, or deleting a Bundle's domain entries.

#### [manage-claude/claude-tag-api/domain-rules](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/domain-rules.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/domain-rules)]

Reference for domain entry endpoints and fields, with order of precedence and the requests entries don't cover.

### Changed documents

#### [agents-and-tools/tool-use/advisor-tool](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/advisor-tool.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)]

* When resuming a turn with a token, `max_uses` applies per request, so a turn can exceed it. [[line 360](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/advisor-tool.md?plain=1#L360)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#tool-parameters)]
* `pause_turn` responses should be continued with the resumption token when Resumable Messages are enabled. A continuation without the token can return a 400. [[line 839](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/advisor-tool.md?plain=1#L839)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#resuming-a-paused-turn)]

#### [agents-and-tools/tool-use/fine-grained-tool-streaming](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/fine-grained-tool-streaming.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/fine-grained-tool-streaming)]

* Strict tool input can arrive in larger parts or all at once, even with fine-grained streaming on. [[line 552](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/fine-grained-tool-streaming.md?plain=1#L552)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/fine-grained-tool-streaming#how-to-use-fine-grained-tool-streaming)]

#### [agents-and-tools/tool-use/server-tools](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/server-tools.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools)]

* Added guidance on handling `pause_turn` with Resumable Messages. [[line 425](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/server-tools.md?plain=1#L425)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/server-tools#the-server-side-loop-and-pause_turn)]

#### [agents-and-tools/tool-use/strict-tool-use](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/strict-tool-use.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)]

* New explanation of what happens when a strict tool call doesn't match its schema on models later than Claude 5.5: fewer tool calls than expected with no error, effects on thinking and token limits, and the streaming behavior of strict tool input. [[lines 461-473](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/strict-tool-use.md?plain=1#L461-L473)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use#when-a-call-doesnt-match)]

#### [agents-and-tools/tool-use/tool-runner](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/tool-runner.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner)]

* New "When output doesn't match its schema" section: the runner exits its loop on the relevant stop reason, and some streams can end with an API error where message threads are used. [[lines 847-860](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/agents-and-tools/tool-use/tool-runner.md?plain=1#L847-L860)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner#when-output-doesnt-match-its-schema)]

#### [build-with-claude/streaming](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/streaming.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/streaming)]

* With Resumable Messages, `content_block_stop` can carry `incomplete: true`, and that block isn't part of the final content. [[line 360](https://github.com/gpambrozo/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/streaming.md?plain=1#L360)] [[Source](https://platform.claude.com/docs/en/build-with-claude/streaming#event-types)]
* Strict tool input may arrive at the end of the call and the `tool_use` block can stay open. [[line 409](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/streaming.md?plain=1#L409)] [[Source](https://platform.claude.com/docs/en/build-with-claude/streaming#input-json-delta)]
* Error recovery: streams using structured outputs or strict tools should be discarded and resent, not continued. A new section covers resuming with a token. [[lines 1650-1657](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/streaming.md?plain=1#L1650-L1657)] [[Source](https://platform.claude.com/docs/en/build-with-claude/streaming#error-recovery-best-practices)]

#### [build-with-claude/structured-outputs](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/structured-outputs.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)]

* Added a link to the new Claude 5.5 and earlier page. A stop reason now signals schema mismatch on later models. [[lines 54-62](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/structured-outputs.md?plain=1#L54-L62)] [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs#when-to-use-structured-outputs)]
* Expanded considerations: check stop reasons before parsing, unenforced values, server tool handling, latency from schema compilation, and billing on mismatch. [[lines 520-529](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/structured-outputs.md?plain=1#L520-L529)] [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs#considerations)]
* New "Streaming structured outputs" section: output arrives key by key, `ping` events can be 30 seconds apart, and some values arrive all at once. [[lines 529-545](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/structured-outputs.md?plain=1#L529-L545)] [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs#streaming-structured-outputs)]
* Citations are incompatible with JSON outputs and return a 400 error. [[line 554](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/structured-outputs.md?plain=1#L554)] [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs#feature-compatibility)]

#### [build-with-claude/structured-outputs/schema-rules](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/structured-outputs/schema-rules.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules)]

* Substantially revised: supported schema features, property order, complexity limits, and schema compilation.

#### [build-with-claude/structured-outputs/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/structured-outputs/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)]

* Substantially expanded, with sections on cut-off JSON, schema errors, unexpected values, and schema enforcement failures.

#### [build-with-claude/thinking-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/build-with-claude/thinking-troubleshooting.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/thinking-troubleshooting)]

* Added a short note (2 lines), likely on resumption interplay.

#### [manage-claude/analytics-api](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/analytics-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/analytics-api)]

* Added 4 lines of new content.

#### [manage-claude/api-and-data-retention](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/api-and-data-retention.md) [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention)]

* HIPAA readiness is enforced at the organization level. Orgs that need both HIPAA-ready and general-purpose access should use separate organizations. [[line 112](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L112)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#getting-started-with-hipaa-readiness)]
* Controls can take up to an hour to apply after accepting the agreement. The signed BAA is the source of truth for covered features. [[lines 132-150](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L132-L150)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#enable-in-the-console-standard-baa)]
* New "HIPAA error handling" section: a `400` `invalid_request_error` names the ineligible features, such as `code_execution`. A successful request doesn't prove coverage. [[lines 150-172](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L150-L172)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#build-with-eligible-features)]
* Removed a paragraph on structured outputs and strict tool use data handling. [[line 106](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/api-and-data-retention.md?plain=1#L106)] [[Source](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#getting-started-with-hipaa-readiness)]

#### [manage-claude/claude-tag-api](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api)]

* Defines a Bundle as a named set of access to tools, and links to the new credential and domain reference pages. [[lines 32-460](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api.md?plain=1#L32-L460)] [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api#how-the-claude-tag-api-works)]

#### [manage-claude/claude-tag-api/activity-feed-events](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/activity-feed-events.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/activity-feed-events)]

* New events: `ccr_agent_proxy_credential_created`, `_updated`, `_rotated`, `_deleted`, and `ccr_agent_proxy_rule_created`, `_updated`, `_deleted`, with their ID fields. [[lines 46-82](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/activity-feed-events.md?plain=1#L46-L82)] [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/activity-feed-events#event-types)]
* New "Credential and domain entry changes" section: event fields, which event each way of replacing a secret records, and the limits on what is logged. [[lines 152-198](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/activity-feed-events.md?plain=1#L152-L198)] [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/activity-feed-events#credential-and-domain-entry-changes)]

#### [manage-claude/claude-tag-api/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/troubleshooting)]

* Substantially revised, with new troubleshooting entries for credentials and domain entries.

#### [manage-claude/claude-tag-api/bundle-rules-and-limits](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/bundle-rules-and-limits.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/bundle-rules-and-limits)]

* Updated Bundle rules and limits, including the new credential and domain features.

#### [manage-claude/claude-tag-api/rules-and-limits](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/claude-tag-api/rules-and-limits.md) [[Source](https://platform.claude.com/docs/en/manage-claude/claude-tag-api/rules-and-limits)]

* Updated shared rules and limits for the new credential and domain endpoints.

#### [manage-claude/user-profiles/attribute-requests](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/manage-claude/user-profiles/attribute-requests.md) [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/attribute-requests)]

* Added 11 lines of new content on attribute requests.

#### [managed-agents/self-hosted/kubernetes](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/managed-agents/self-hosted/kubernetes.md) [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/kubernetes)]

* Revised the Kubernetes setup steps, including the certificate generation command (now wrapped in a `umask 077` subshell). [[line 108](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/managed-agents/self-hosted/kubernetes.md?plain=1#L108)] [[Source](https://platform.claude.com/docs/en/managed-agents/self-hosted/kubernetes#install-the-stack)]

#### [Java SDK version bumps](https://github.com/gpambrozio/ClaudeDocs/blob/b79c1546a99024c6476ed58f11bac4c7532938df/docs-md/api/cli-sdks-libraries/sdks/java.md) [[Source](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/java)]

* The Java SDK is bumped from 3.26.0 to 3.27.0 in the install snippets across the docs. The `docs-md/api/api/` SDK reference pages were also regenerated (about 1,500 files).
