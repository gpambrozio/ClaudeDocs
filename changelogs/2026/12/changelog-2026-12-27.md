# [Claude docs changes for December 27th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/b80110204a1e31a6b0a85c51e82296e19836cb5f) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/b80110204a1e31a6b0a85c51e82296e19836cb5f)]

## Executive Summary
- New permissions section explains that Read/Edit rules don't cover files opened by MCP servers, and lists controls to limit that access (deny MCP file tools, deny `ReadMcpResourceTool`, PreToolUse hooks).
- Managed MCP docs clarify that `deniedMcpServers` `serverCommand` entries block only the exact command, and recommend a managed allowlist for real enforcement.
- Desktop worktree sessions are now documented in detail: where MCP servers start, where project configuration is read, and the exceptions such as SSH sessions on a subfolder.

## New Claude Code versions

No new Claude Code versions today.

-----

## Claude Code changes

### Changed documents

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* New section: with Worktree on, stdio MCP servers start in the main checkout, but some sessions (such as SSH on a repository subfolder) start them in the worktree. `CLAUDE_PROJECT_DIR` shows where each server starts, and `claude --worktree` from a terminal runs them in the worktree. [[lines 589-593](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/desktop.md?plain=1#L589-L593)] [[Source](https://code.claude.com/docs/en/desktop#where-mcp-servers-start-in-a-worktree-session)]
* Desktop can run several copies of an MCP server from `claude_desktop_config.json` at once, so servers using fixed ports, lock files, data files or background sync must tolerate this. [[line 1577](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/desktop.md?plain=1#L1577)] [[Source](https://code.claude.com/docs/en/desktop#mcp-servers-from-the-claude-desktop-chat-app)]

#### [managed-mcp](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/managed-mcp.md) [[Source](https://code.claude.com/docs/en/managed-mcp)]

* Clarified that `serverName` entries are not a security control and pointed to a managed allowlist using `serverCommand`/`serverUrl`. [[line 292](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/managed-mcp.md?plain=1#L292)] [[Source](https://code.claude.com/docs/en/managed-mcp#how-servername-entries-match)]
* A `serverCommand` entry in `deniedMcpServers` blocks only the exact command listed. Recommended approach is to allowlist each local server by command and each remote one by URL. [[line 310](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/managed-mcp.md?plain=1#L310)] [[Source](https://code.claude.com/docs/en/managed-mcp#how-servercommand-entries-match)]
* Noted allowlist gaps: some servers skip the check, claude.ai connectors aren't filtered in desktop local/SSH sessions, and cloud connectors may have non-matching URLs. [[line 312](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/managed-mcp.md?plain=1#L312)] [[Source](https://code.claude.com/docs/en/managed-mcp#how-servercommand-entries-match)]

#### [managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/managed-settings.md) [[Source](https://code.claude.com/docs/en/managed-settings)]

* Warned that `Read` rules alone don't stop scripts and MCP servers from opening denied files, and linked to the managed MCP allowlist. [[line 46](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/managed-settings.md?plain=1#L46)] [[Source](https://code.claude.com/docs/en/managed-settings#deploy-a-managed-settings-file)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* Reworded guidance on denying `ReadMcpResourceTool` to block resource reads on every server, including supporting files of allowed skills. [[line 2031](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/mcp.md?plain=1#L2031)] [[Source](https://code.claude.com/docs/en/mcp#set-rules-for-a-servers-skills)]

#### [permissions](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/permissions.md) [[Source](https://code.claude.com/docs/en/permissions)]

* New section "Limit file access through MCP servers": Read/Edit rules don't cover files MCP servers open themselves. Controls: deny MCP file tools (e.g. `mcp__*__read_file`), deny `ReadMcpResourceTool`, or use a PreToolUse command hook with `"onFailure": "block"` to check paths. [[lines 424-431](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/permissions.md?plain=1#L424-L431)] [[Source](https://code.claude.com/docs/en/permissions#limit-file-access-through-mcp-servers)]
* `blockReadsOutsideWorkingDirectories` doesn't limit which files an MCP server opens. [[line 779](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/permissions.md?plain=1#L779)] [[Source](https://code.claude.com/docs/en/permissions#block-file-tool-reads-and-writes-outside-the-working-directories)]

#### [plugins/loading](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/plugins/loading.md) [[Source](https://code.claude.com/docs/en/plugins/loading)]

* In desktop worktree sessions a plugin *may* (rather than always) load from the main checkout's `.claude/skills/`; link updated to the new worktree section. [[line 101](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/plugins/loading.md?plain=1#L101)] [[Source](https://code.claude.com/docs/en/plugins/loading#check-why-a-repository-plugin-didnt-load)]

#### [server-managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/server-managed-settings.md) [[Source](https://code.claude.com/docs/en/server-managed-settings)]

* Deny-rule limits are now a list: `Bash(curl *)` misses `sh -c 'curl …'`, and `Read` rules alone don't stop scripts or MCP servers from opening denied files (use a managed MCP allowlist). [[lines 75-79](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/server-managed-settings.md?plain=1#L75-L79)] [[Source](https://code.claude.com/docs/en/server-managed-settings#configure-server-managed-settings)]

#### [worktrees](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/worktrees.md) [[Source](https://code.claude.com/docs/en/worktrees)]

* New "Worktree sessions from the desktop app" section: project config, hooks and `${CLAUDE_PROJECT_DIR}` use the main checkout root, while `CLAUDE.md` and `.claude/rules/` load from the worktree. Some sessions (e.g. SSH on a subfolder) use the worktree for everything. [[lines 291-299](https://github.com/gpambrozio/ClaudeDocs/blob/b80110204a1e31a6b0a85c51e82296e19836cb5f/docs-md/claude-code/worktrees.md?plain=1#L291-L299)] [[Source](https://code.claude.com/docs/en/worktrees#worktree-sessions-from-the-desktop-app)]

-----

## API changes

No API documentation changes today.
