# [Claude docs changes for December 6th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/5c9754426f812d5f7c50db2d54b7c6141b8e5076) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/5c9754426f812d5f7c50db2d54b7c6141b8e5076)]

## Executive Summary
- New beta feature: Claude Code can send files from your computer to claude.ai connectors (up to 499 MiB), with a permission prompt on the first transfer to each connector, even in `bypassPermissions` mode.
- Nested interactive sessions (started inside another Claude Code session) are now documented as hidden from the `--resume` picker. The docs explain how to resume them and how `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE` works.
- `/ship` troubleshooting has new entries for files that are left out of the commit, such as `CLAUDE.md` and workflow files.
- API reference error docs now label error codes as `error_code: "..."`. The Java reference also gained sections that were missing.

## New Claude Code versions

No new versions today.

-----

## Claude Code changes

### Changed documents

#### [code-mode](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/code-mode.md) [[Source](https://code.claude.com/docs/en/code-mode)]

* Added a Code Mode limitation: you can't use connector file transfers. [[line 41](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/code-mode.md?plain=1#L41)] [[Source](https://code.claude.com/docs/en/code-mode#code-mode-limitations)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* `CLAUDE_CODE_CHILD_SESSION` description was shortened. The details about nested sessions being excluded from resume and history were removed. [[line 222](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/env-vars.md?plain=1#L222)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE` was rewritten. It now saves an interactive session and its prompt history when started inside another Claude Code session. [[line 315](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/env-vars.md?plain=1#L315)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* Turning off feature-flag fetching also disables connector file transfers in local sessions. [[line 611](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/env-vars.md?plain=1#L611)] [[Source](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Added "No file was sent" error entries for connector file transfers (first-time approval and organization policy). [[lines 420-421](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/errors.md?plain=1#L420-L421)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* Rewrote the "Transcript saving is off" section. It now says the notice appears when you start a session inside another session that has saving off. It offers `/export` or restarting with `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1`. It also says that before v2.1.337 nested sessions weren't saved. The tmux and marker-leak explanations were removed. [[lines 6159-6170](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/errors.md?plain=1#L6159-L6170)] [[Source](https://code.claude.com/docs/en/errors#transcript-saving-is-off-because-of-an-inherited-claude_code_child_session-marker)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* New "Send files to a connector" section (beta). It covers requirements: interactive local session, v2.1.333+, feature-flag fetching on, Code Mode off, no custom `ANTHROPIC_BASE_URL`, a connector from the Anthropic Directory, and a 499 MiB limit. It also covers the Team/Enterprise admin setting. [[lines 1608-1635](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/mcp.md?plain=1#L1608-L1635)] [[Source](https://code.claude.com/docs/en/mcp#send-files-to-a-connector)]
* New "Approve files sent to a connector" section. The first transfer to each connector other than Google Drive, Gmail, and Microsoft 365 needs approval, even in auto or `bypassPermissions` mode, and fails in `dontAsk` mode. [[lines 1627-1635](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/mcp.md?plain=1#L1627-L1635)] [[Source](https://code.claude.com/docs/en/mcp#file-transfer-requirements)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* Added the first connector file transfer to the list of actions that are never auto-approved. Allow rules, `PreToolUse` hooks, and the auto-mode classifier can't approve it. [[line 35](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/permission-modes.md?plain=1#L35)] [[lines 599-608](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/permission-modes.md?plain=1#L599-L608)] [[line 675](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/permission-modes.md?plain=1#L675)] [[Source](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves)]

#### [sessions](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/sessions.md) [[Source](https://code.claude.com/docs/en/sessions)]

* Sessions started inside another session don't appear in the picker or in `claude --continue` in terminals you opened yourself. To resume one, use `claude --resume <session-id>`. To see future ones in the picker, set `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1`. [[lines 126-130](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/sessions.md?plain=1#L126-L130)] [[Source](https://code.claude.com/docs/en/sessions#where-the-session-picker-looks)]

#### [ship-command-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/ship-command-troubleshooting.md) [[Source](https://code.claude.com/docs/en/ship-command-troubleshooting)]

* The row for config files now matches the actual message, "Your work changes files that can run code or set rules elsewhere". [[line 84](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/ship-command-troubleshooting.md?plain=1#L84)] [[Source](https://code.claude.com/docs/en/ship-command-troubleshooting#public-repositories-and-files-that-ship-doesnt-commit)]
* New row for "Not in the commit:" files such as `CLAUDE.md` or workflows. Commit them on the PR branch, then push manually. [[line 227](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/claude-code/ship-command-troubleshooting.md?plain=1#L227)] [[Source](https://code.claude.com/docs/en/ship-command-troubleshooting#pull-request-results-that-you-didnt-expect)]

-----

## API changes

### Changed documents

#### [api/messages](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/api/api/messages.md) [[Source](https://platform.claude.com/docs/en/api/messages)]

* Error code listings (compaction, thread, tool, image errors) are now labeled `error_code: "..."`. The same change was made across the beta, environments, organization, `claude_tag`, files, CLI and C# references. [[lines 39971-40199](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/api/api/messages.md?plain=1#L39971-L40199)] [[Source](https://platform.claude.com/docs/en/api/messages#available_tools_limit_exceeded)]

#### [api/java/messages](https://github.com/gpambrozio/ClaudeDocs/blob/5c9754426f812d5f7c50db2d54b7c6141b8e5076/docs-md/api/api/java/messages.md) [[Source](https://platform.claude.com/docs/en/api/java/messages)]

* The Java reference gained about 36 lines of content in this file. The Java `beta`, `beta/environments`, and `beta/environments/work` references gained similar additions, matching the other SDK languages.
