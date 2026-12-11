# [Claude docs changes for December 11th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/c707933d61a29073af3da1e96242ecfc3ae5f162) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/c707933d61a29073af3da1e96242ecfc3ae5f162)]

Note: nearly every page was touched by a boilerplate "Documentation Index" / search-API preamble added at the top of each file. That is not listed below; only substantive changes are.

## Executive Summary
- Claude Code 2.1.345 adds resuming failed or stopped workflows (`p` in `/workflows`), Workforce Identity (Vertex AI) and Microsoft Entra ID (Foundry) sign-in, and several new managed settings and hook inputs.
- New Claude Enterprise **project tags** Admin API (beta) for classifying usage and cost by cost center or other codes, with four new guide pages and new `apps` endpoints in the API reference.
- Hooks gain a new `Interrupt` event and a clearer timeouts section; MCP tool timeouts are documented more precisely.
- Claude Approvals policy gains organization-wide policies (via a `claude-config` repo), `nested: bypass`, and a `settings/repo_visibility` fact.
- Auto mode behavior changed: sandboxed Bash commands are checked like any other, and hook approvals from skills, commands and agents are ignored.

## New Claude Code versions

### [2.1.345](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/versions/2.1.345.md)

#### New features

* Resume workflows that failed or were stopped by pressing `p` in `/workflows`; finished agents don't rerun
* Shift-click to select text in fullscreen mode
* Notice that fast mode draws from usage credits (at startup and in `/fast`)
* Automatic model switching for messages flagged as cryptanalysis (Fable 5.2 to Fable 5.1, Opus 5.5 to Opus 5)
* Workforce Identity (Vertex AI) and Microsoft Entra ID (Foundry) sign-in in `/login` for organizations managed in the Enterprise Admin Console
* New managed settings: `permissions.webFetchAllowRulesSkipAsk` and `sandbox.allowManagedExcludedCommandsOnly`
* Tool, permission and Stop hooks now receive `model` and `context_window.context_window_size`
* OpenTelemetry: `canonical_model`, per-request cost and context window size, and an event for plugins that fail to load
* Warnings on Bedrock and Vertex for mismatched region/model settings or partial `[1m]` usage
* VS Code: tools that let Claude see recent terminal commands and open tabs, with permission rules to ask or disable
* Claude Code on the web: message box in a running subagent's panel; "Retry on any runner" for admins
* Remote Control: Fast mode switch in the model menu at claude.ai/code
* Self-hosted runner: step timing logs/metrics and new warnings

#### Existing feature improvements

* Startup: the prompt can appear up to 2 seconds sooner
* Screen reader mode: better selection announcements and `/` and `@` suggestion navigation
* Automatic session titles now name the goal of the work
* Lower token use for subagent status lines behind an `ANTHROPIC_BASE_URL` proxy
* `/autocompact` size is saved for later cloud sessions; scheduled task runs retry on temporary startup problems
* Plan mode: Claude decides whether to use Explore and Plan agents
* After Claude asks a question, other planned actions in the same reply no longer run
* `/release-notes` renamed `/changelog` (old name still works); `claude login`/`logout` point to `claude auth login`/`logout`
* Auto mode ignores approvals from skill/command/agent hooks and checks sandboxed Bash commands like any other (`sandbox.autoAllowBashIfSandboxed` no longer approves them)
* `/model` on Bedrock and Vertex lists older versions than a pinned one; use `modelPicker` for your own list
* Breaking: invalid managed `sandbox` values are no longer ignored and can restrict commands or stop startup; `claude doctor` lists them
* Breaking (self-hosted runner): changes to what is passed to git, `--base-dir` permissions on macOS/Linux, `--hooks-dir` timeouts, and system prompt flags
* Claude Tag in Slack is now generally available on Team and Enterprise plans

#### Major bug fixes

* Fixed `npm install` on Node.js 18/20 installing an old version (2.1.197)
* Fixed conversations stuck on "Prompt is too long" when MCP tools are too large
* Fixed MCP servers skipped for up to 15 minutes after settings fixes, and an unrelated process sometimes being killed when stopping a local MCP server
* Fixed plugins being uninstalled after a rename or bad `marketplace.json`, and plugin install failing for official plugins on fresh machines
* Fixed `/model` on Bedrock/Vertex/Foundry leaving an unusable model, and wrong defaults for Enterprise members
* Fixed rewind overwriting user changes after a refused edit
* Fixed background hooks failing silently and `$CLAUDE_PROJECT_DIR` being wrong after `/cd`
* Fixed worktree sessions and subagents refusing ordinary Bash commands, and locked or deleted subagent worktrees
* Fixed subagents in scheduled tasks receiving the whole task
* Fixed `claude purge` reporting success while leaving data behind with symlinked directories
* Fixed Linux sandbox startup failures and `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` breaking `~/.profile`
* Fixed `/voice on` being refused, and cloud/Remote Control sessions hanging on permission prompts
* Windows: fixed garbled CJK output and subagent/workflow failures after sleep

-----

## Claude Code changes

### Changed documents

#### [approvals-policy](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/approvals-policy.md) [[Source](https://code.claude.com/docs/en/approvals-policy)]

* New `nested: bypass` option lets a parent policy file bypass nested files' rules. [[line 83](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/approvals-policy.md?plain=1#L83)] [[Source](https://code.claude.com/docs/en/approvals-policy#policy-files-in-subdirectories)]
* New `settings/repo_visibility` fact (`public`, `internal`, `private`). [[line 166](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/approvals-policy.md?plain=1#L166)] [[Source](https://code.claude.com/docs/en/approvals-policy#if)]
* Billing and `reuse` guidance for `claude/code_review` and classifiers under `advisory`. [[lines 219-223](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/approvals-policy.md?plain=1#L219-L223)] [[Source](https://code.claude.com/docs/en/approvals-policy#advisory)]
* New "Organization policy" section: a `claude-config` repository holds org-wide rules with `org:` path patterns and shared classifiers. [[lines 392-477](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/approvals-policy.md?plain=1#L392-L477)] [[Source](https://code.claude.com/docs/en/approvals-policy#organization-policy)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* `CLAUDE_CODE_AUTO_MODE_SERVER`, `CLAUDE_CODE_NEW_INIT` and `CLAUDE_CODE_SIMPLE` descriptions revised; channels listed among features unavailable with fetching off. [[line 631](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/env-vars.md?plain=1#L631)] [[Source](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* New entries: disabled-organization API key error, `claude purge` "Couldn't delete" errors, and LLM gateway mismatch messages. [[lines 91-572](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/errors.md?plain=1#L91-L572)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* Auto mode denials in `-p` runs now point to a "permission host" and PermissionRequest hooks. [[lines 949-972](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/errors.md?plain=1#L949-L972)] [[Source](https://code.claude.com/docs/en/errors#auto-mode-cannot-determine-the-safety-of-an-action)]

#### [glossary](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/glossary.md) [[Source](https://code.claude.com/docs/en/glossary)]

* New entries including Advisor, Agent view, Background session, Claude Ship, Code Mode, Dynamic workflow and Fork. [[lines 23-212](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/glossary.md?plain=1#L23-L212)] [[Source](https://code.claude.com/docs/en/glossary#advisor)]
* Agent teams described as experimental and disabled by default; Dispatch marked as retired. [[line 37](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/glossary.md?plain=1#L37)] [[Source](https://code.claude.com/docs/en/glossary#agent-teams)]

#### [hooks](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/hooks.md) [[Source](https://code.claude.com/docs/en/hooks)]

* New `Interrupt` event (matcher: `user`, `session`, `system`); output is ignored except `terminalSequence`, and `async` is ignored. [[line 62](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/hooks.md?plain=1#L62)] [[Source](https://code.claude.com/docs/en/hooks#hook-lifecycle)]
* New consolidated Timeouts section with per-event defaults (30s for UserPromptSubmit/Interrupt/model-switch hooks, 10s MessageDisplay, 1.5s shared SessionEnd budget). [[line 941](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/hooks.md?plain=1#L941)] [[Source](https://code.claude.com/docs/en/hooks#timeouts)]
* `mcp_tool` hooks must return a single JSON text item to block or add context. [[line 604](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/hooks.md?plain=1#L604)] [[Source](https://code.claude.com/docs/en/hooks#how-the-tools-result-is-read)]
* `continue: false` now ends the turn; inside a subagent only that subagent stops. [[line 1154](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/hooks.md?plain=1#L1154)] [[Source](https://code.claude.com/docs/en/hooks#json-output)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* Rewritten tool timeout section: per-server `timeout` (min 1000 ms) overrides `MCP_TOOL_TIMEOUT` (default about 28 hours), plus idle timeouts via `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`. [[line 469](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/mcp.md?plain=1#L469)] [[Source](https://code.claude.com/docs/en/mcp#time-limits-on-mcp-tool-calls)]
* `CLAUDE_PROJECT_DIR` for stdio servers matches the hooks variable. [[line 127](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/mcp.md?plain=1#L127)] [[Source](https://code.claude.com/docs/en/mcp#option-3-add-a-local-stdio-server)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* `bypassPermissions` now "everything, with a few exceptions"; critical-path `rm` handling reworded. [[line 34](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/permission-modes.md?plain=1#L34)] [[Source](https://code.claude.com/docs/en/permission-modes#available-modes)]
* Non-interactive `-p` runs without a permission host keep working after repeated auto mode blocks. [[line 574](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/permission-modes.md?plain=1#L574)] [[Source](https://code.claude.com/docs/en/permission-modes#repeated-block-thresholds)]

#### [prompt-library](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/prompt-library.md) [[Source](https://code.claude.com/docs/en/prompt-library)]

* Many new example prompts added (orientation, explaining code, spec interviews, meeting-to-tickets, mockup-to-prototype). [[lines 21-101](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/prompt-library.md?plain=1#L21-L101)] [[Source](https://code.claude.com/docs/en/prompt-library#prompt-library)]

#### [self-hosted-environments-deploy](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/self-hosted-environments-deploy.md) [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy)]

* New walkthrough to check whether auto mode's server-side review reaches runner sessions (search the log for `auto mode server check`). [[lines 1110-1173](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/self-hosted-environments-deploy.md?plain=1#L1110-L1173)] [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy#check-whether-auto-modes-server-side-review-reaches-your-sessions)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* Effort-level cap clarified (client-side, requires v2.1.267+). [[line 522](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/settings-reference.md?plain=1#L522)] [[Source](https://code.claude.com/docs/en/settings-reference#maxeffortlevel)]
* `useAutoModeDuringPlan` appears in `/config`; sandbox filesystem lists no longer automatically add permission-rule paths. [[line 950](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/settings-reference.md?plain=1#L950)] [[Source](https://code.claude.com/docs/en/settings-reference#useautomodeduringplan)]

#### [vs-code](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/vs-code.md) [[Source](https://code.claude.com/docs/en/vs-code)]

* Now includes a table of contents linking to the other VS Code pages, including reading terminal commands and open tabs and controlling that access. [[lines 23-121](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/claude-code/vs-code.md?plain=1#L23-L121)] [[Source](https://code.claude.com/docs/en/vs-code#use-claude-code-in-vs-code)]

-----

## API changes

### New Documents

#### [project-tags](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/api/manage-claude/project-tags.md) [[Source](https://platform.claude.com/docs/en/manage-claude/project-tags)]

Beta guide (header `ce-project-tags-2026-10-09`) for classifying Claude Enterprise usage and cost by project tags, such as a `cost_code` set to `CC-4410`, applied to claude.ai projects through the Admin API. Explains when to use them and how they work. Related subpages: [project-ids](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/api/manage-claude/project-tags/project-ids.md) (finding project IDs), [rules-and-limits](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/api/manage-claude/project-tags/rules-and-limits.md) (key/value rules, archiving, rate limits), and [troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/api/manage-claude/project-tags/troubleshooting.md).

#### [apps](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/api/api/beta/organization/apps.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/apps)]

New Admin API reference for `Beta › Organization › Apps`: list/get project tag keys, list/add tag values, and get/update project tags, with matching pages under `apps/project_tag_keys`, `apps/project_tag_keys/values`, `apps/projects` and `apps/projects/tags`.

### Changed documents

#### [beta (organization)](https://github.com/gpambrozio/ClaudeDocs/blob/c707933d61a29073af3da1e96242ecfc3ae5f162/docs-md/api/api/beta/organization.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization)]

* Added the project tag endpoints, the `ce-project-tags-2026-10-09` beta header, and the `invalid_tag_value` error type (values must be 1-256 characters, no `anthropic:` prefix). The same additions appear in the language SDK/CLI beta references (Go, Python, TypeScript, Java, Ruby, PHP, C#, CLI, and `api/beta`).
