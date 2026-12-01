# [Claude docs changes for Dec 1st, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/173fd0aa2206e2fcb80b4cef44298fac614d06fb) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/173fd0aa2206e2fcb80b4cef44298fac614d06fb)]

## Executive Summary
- Claude Code 2.1.333 adds a large set of mod APIs (session loading, streaming HTTP and model calls, file compare-and-set, UI render sites, telemetry), `REVIEW.md` support in `/code-review`, and many hang and memory fixes.
- Claude Sonnet 4.5 is now retired on the Claude API, and fast mode for Claude Opus 4.8 is removed. Requests with `speed: "fast"` on Opus 4.8 now return an error, so migrate to Opus 5.5.
- Projects (the Project coordinator experience) is now in public beta, and the Claude Code docs for it were substantially rewritten. The Analytics and Compliance APIs now cover it.
- New beta API reference pages cover the Compliance review endpoints and Google provider data controls. New Manage Claude guides cover API keys, user profiles and admin scopes.
- Claude Code docs add a countdown for repeated auto mode blocks, Kerberos sign-in for Desktop SSH sessions, and how `availableModels` applies to Cowork.

## New Claude Code versions

### [2.1.333](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/versions/2.1.333.md)

#### New features

* `/code-review` local reviews now follow the root `REVIEW.md` on the repository's default branch
* Claude can stop one running agent of a workflow while the others continue
* `/plugin` has a Built-in tab listing built-in plugins and showing which ones your organization locks on or off
* `claude plugin validate` shows a `Runs` list of the commands and servers a plugin names. With `--json` it also shows the names a mod registers.
* New `CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP=1` option for slow PowerShell parsers
* Mod APIs:
  * Mods can send their own records to your OpenTelemetry collector as `claude_code.plugin_event`.
  * New session APIs: `$.session.load` (resume, clear, branch or rewind), `$.session.messages({ id })` for reading other saved sessions, `$.session.waitUntil`, and named rows with `$.session.append`.
  * New events: `session.load` (can be vetoed), `session.state`, `ui.key`, and `session.end` on restart or unload.
  * New streaming and I/O APIs: `$.http.stream`, `$.model.stream`, `$.model.complete` with `schema` and `thinking`, and streaming noun methods written as `async function*`.
  * `$.fs.remove`, `$.fs.rename`, `$.fs.copy` and byte writes. Compare-and-set (`ifVersion`) on `$.fs` and `$.store`.
  * New UI APIs: `$.ui.render`, the `CommandRow`, `Ask` and `Placeholder` render sites, `wait` on `$.ui.open`, and toast `place`, `key` and `priority`.
  * `lasts: "transcript"` for `$.state.set`, `consent` and `wait: false` for `$.prompt.submit`, and tool traits for `$.tool.register`.
  * `terminal` and `sandbox` options for `$.process`.

#### Existing feature improvements

* Gateway: the 429 for a reached user spend limit now includes `error.details.error_code: spend_limit_reached`
* Added a notice when a held message from another session expires unanswered
* Self-hosted runner: a subagent resumed by a new Claude Code process shows a one-time notice that earlier unpushed file changes may be gone
* `/model` and SDK model switches now retry for up to 2.5 seconds on "overloaded" answers
* Added a `Used by` row in `/plugin` listing mods that call a noun another mod provides
* `asyncRewake` hooks that keep exiting with code 2 now stop waking Claude after 8 wakes in a row (`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`)

#### Major bug fixes

* Fixed several 10-minute hangs: a slow `git status` on the first prompt, token count requests with no answer, HTTP MCP servers that close the stream, and `!` commands that read stdin in cloud and headless sessions
* Fixed multi-gigabyte memory growth and 100% CPU in several cases: many file changes on Linux, OpenTelemetry content logging, language server diagnostics, large hook or MCP output, and workflow scripts that log in a loop
* Fixed `claude -p` losing the end of piped output when the reader lagged
* Fixed background sessions failing with a model error when the account lacks the resolved model
* Fixed `/rewind` deleting a file that was later restored, and a queued message being sent without the interrupted tool's result after Esc
* Fixed Edit silently dropping the last byte of UTF-16LE files with an odd byte count
* Fixed agent team inbox message loss, and a remote MCP tool running twice when a session moves to the background
* Fixed Windows idle CPU use and tool calls being refused at the root of some network drives
* Fixed rules, skills and agents with Windows line endings ignoring headers that contain an unquoted colon or glob

-----

## Claude Code changes

### New Documents

None.

### Changed documents

#### [claude-code-on-the-web](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/claude-code-on-the-web.md) [[Source](https://code.claude.com/docs/en/claude-code-on-the-web)]

* Context management rewritten: cloud sessions on older models (Haiku 4.5, Sonnet 4.5, Opus 4.5 and earlier, and extended-context Sonnet/Opus 4.6) can hit the context limit before compacting. Other models compact before the auto-compact window, and you can set a smaller `CLAUDE_CODE_AUTO_COMPACT_WINDOW`. [[lines 294-299](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L294-L299)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#manage-context)]

#### [claude-projects](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/claude-projects.md) [[Source](https://code.claude.com/docs/en/claude-projects)]

* Projects are in public beta, with per-plan availability notes: a waitlist for Pro/Max/Ultra, an Owner must turn it on for Team/Enterprise, and Enterprise Standard and Chat seats use claude.ai. [[line 7](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/claude-projects.md?plain=1#L7)] [[Source](https://code.claude.com/docs/en/claude-projects#let-claude-coordinate-ongoing-work-with-projects)]
* New "What you can do with a project" section, a Prerequisites section, and a description of classic projects (no threads). [[line 21](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/claude-projects.md?plain=1#L21)] [[Source](https://code.claude.com/docs/en/claude-projects#what-you-can-do-with-a-project)]
* New "Continue in project" path to turn a cloud session into a project (not available on Team and Enterprise). The first-project setup now posts Setup recommendations. [[line 69](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/claude-projects.md?plain=1#L69)] [[Source](https://code.claude.com/docs/en/claude-projects#how-a-project-is-organized)]

#### [costs](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/costs.md) [[Source](https://code.claude.com/docs/en/costs)]

* Noted that on some accounts Claude checks in on stalled background commands while you're away, which uses tokens.

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* New "Sign in with Kerberos" section for SSH sessions, with an SSH config example and `kinit` guidance. [[line 1312](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/desktop.md?plain=1#L1312)] [[Source](https://code.claude.com/docs/en/desktop#sign-in-with-kerberos)]
* Remote machines can be Linux, macOS or Windows, and Desktop installs Claude Code on them automatically. [[line 1058](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/desktop.md?plain=1#L1058)] [[Source](https://code.claude.com/docs/en/desktop#ssh-sessions)]
* HTML preview notices in SSH and WSL sessions explained (scripts off, or missing parts). The `disableRemotePreviewScripts` setting now also covers the Files pane, with new user messages and verification steps. [[lines 140-170](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/desktop.md?plain=1#L140-L170)] [[Source](https://code.claude.com/docs/en/desktop#preview-html-files-in-ssh-and-wsl-sessions)]
* Dispatch is being retired and is not available to new users. [[line 609](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/desktop.md?plain=1#L609)] [[Source](https://code.claude.com/docs/en/desktop#sessions-from-dispatch)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Updated temp directory error guidance (symlink and `owned by uid` cases). MCP troubleshooting for `claude -p` now uses `--output-format stream-json --verbose` and the `mcp_servers` field.

#### [fast-mode](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/fast-mode.md) [[Source](https://code.claude.com/docs/en/fast-mode)]

* Fast mode for Opus 4.8 was removed on November 30, 2026 and dropped from the pricing table. Fast mode is supported on Fable 5.2, Opus 5.5 and Opus 5. [[line 15](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/fast-mode.md?plain=1#L15)] [[Source](https://code.claude.com/docs/en/fast-mode#speed-up-responses-with-fast-mode)]
* Switching to Opus 4.8 leaves fast mode on and the API rejects the requests. Run `/fast off` to use it at standard speed. [[line 66](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/fast-mode.md?plain=1#L66)] [[Source](https://code.claude.com/docs/en/fast-mode#switch-models-while-fast-mode-is-on)]
* New "Toggle fast mode while Claude is working" section. [[line 56](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/fast-mode.md?plain=1#L56)] [[Source](https://code.claude.com/docs/en/fast-mode#toggle-fast-mode-while-claude-is-working)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* New "When the allowlist limits Cowork" section: claude.ai can apply `availableModels` to Cowork on Team and Enterprise plans, with different behavior for remote sessions, unified conversations and local sessions. [[lines 331-346](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/model-config.md?plain=1#L331-L346)] [[Source](https://code.claude.com/docs/en/model-config#surface-coverage)]
* Sonnet 4.5 retirement guidance now applies to all providers and all Claude Code versions: replace it wherever your configuration names it. [[line 1044](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/model-config.md?plain=1#L1044)] [[Source](https://code.claude.com/docs/en/model-config#pin-models-for-third-party-deployments)]
* Cloud sessions on most models compact before the auto-compact thresholds. [[line 940](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/model-config.md?plain=1#L940)] [[Source](https://code.claude.com/docs/en/model-config#default-auto-compact-thresholds)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* New "Countdown after three blocks in a row" section: you have two minutes to answer, press Up or Down to keep the prompt waiting, and after that the action is blocked and can be approved from the Recently blocked tab. [[line 572](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/permission-modes.md?plain=1#L572)] [[Source](https://code.claude.com/docs/en/permission-modes#countdown-after-three-blocks-in-a-row)]

#### [plugins/mods/reference](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/plugins/mods/reference.md) [[Source](https://code.claude.com/docs/en/plugins/mods/reference)]

* Restructured the reference: added a "Look up an event, method, or prop" section, and promoted Telemetry, `breakPromptCache`, subagent and `next.to` sections to top level. [[line 1](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/plugins/mods/reference.md?plain=1#L1)] [[Source](https://code.claude.com/docs/en/plugins/mods/reference#mods-reference)]
* Other mods pages (`api`, `create`, `events`, `gallery`, `interface`, `overview`, `test`, `troubleshoot`) were updated to match 2.1.333 and the new structure.

#### [skills](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/skills.md) [[Source](https://code.claude.com/docs/en/skills)]

* A skill you write replaces a bundled skill of the same name unless Claude Code reserves the name. [[line 212](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/skills.md?plain=1#L212)] [[Source](https://code.claude.com/docs/en/skills#resolve-skills-that-share-a-name)]
* `allowed-tools` example now quotes the `${CLAUDE_SKILL_DIR}` path. [[line 521](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/skills.md?plain=1#L521)] [[Source](https://code.claude.com/docs/en/skills#available-string-substitutions)]
* Removed the "Generate visual output" section and its Codebase Visualizer example.

#### [zero-data-retention](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/claude-code/zero-data-retention.md) [[Source](https://code.claude.com/docs/en/zero-data-retention)]

* Artifacts coverage now includes Claude Docs and Claude Sheets, which are not available under ZDR.

-----

## API changes

### New Documents

#### [api/beta/compliance and compliance/review](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/api/beta/compliance.md) [[Source](https://platform.claude.com/docs/en/api/beta/compliance)]

New beta API reference for the Compliance review endpoints: cases (list, retrieve, respond), items (retrieve) and notices (list). Pages cover the HTTP reference and the per-language SDK references.

#### [api/beta/organization/providers/google/projects/data_controls](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/api/beta/organization/providers/google/projects/data_controls.md) [[Source](https://platform.claude.com/docs/en/api/beta/organization/providers/google/projects/data_controls)]

New beta endpoints to retrieve and update Google provider data controls for an organization's projects.

#### [api/beta/user_profiles/providers/google/data_controls](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/api/beta/user_profiles/providers/google/data_controls.md) [[Source](https://platform.claude.com/docs/en/api/beta/user_profiles/providers/google/data_controls)]

New beta endpoints to retrieve and update Google provider data controls for a user profile.

#### [manage-claude/administering-claude](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/manage-claude/administering-claude.md) [[Source](https://platform.claude.com/docs/en/manage-claude/administering-claude)]

New overview of administering Claude on the platform.

#### [manage-claude/api-keys](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/manage-claude/api-keys.md) [[Source](https://platform.claude.com/docs/en/manage-claude/api-keys)]

New guide to API keys, including personal keys, service account keys and expiration.

#### [manage-claude/enterprise-admin-api-key-scopes](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/manage-claude/enterprise-admin-api-key-scopes.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-admin-api-key-scopes)]

New reference for the scopes available to Enterprise admin API keys.

#### [manage-claude/user-profiles (attribute-requests, how-user-profiles-work, manage-profiles, platforms)](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/manage-claude/user-profiles/how-user-profiles-work.md) [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/how-user-profiles-work)]

New guides on how user profiles work, managing profiles, attribute requests and supported platforms.

### Changed documents

#### [api/beta](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/api/beta.md) [[Source](https://platform.claude.com/docs/en/api/beta)]

* The beta API reference, and its per-language SDK variants (Go, Java and others), were regenerated to add the compliance review and Google provider data control endpoints above.

#### [models/sonnet-5-5/whats-new-sonnet-5-5](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/models/sonnet-5-5/whats-new-sonnet-5-5.md) [[Source](https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5)]

* Reworded how text between tool calls comes back in `thinking` blocks: an application that reads only `text` blocks stops showing those notes. [[line 17](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/models/sonnet-5-5/whats-new-sonnet-5-5.md?plain=1#L17)] [[Source](https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5#whats-new-sonnet-5-5)]
* The six-item migration checklist was replaced with a pointer to the migration guide's checklist. [[line 193](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/models/sonnet-5-5/whats-new-sonnet-5-5.md?plain=1#L193)] [[Source](https://platform.claude.com/docs/en/models/sonnet-5-5/whats-new-sonnet-5-5#migrate-from-claude-sonnet-5)]

#### [release-notes/overview](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/release-notes/overview.md) [[Source](https://platform.claude.com/docs/en/release-notes/overview)]

* November 30, 2026: the Analytics API reports usage of the new projects experience at `GET /v1/organizations/analytics/projects`. The Compliance API covers the new projects, with a `project_ids[]` filter on remote sessions. [[line 15](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/release-notes/overview.md?plain=1#L15)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#november-30-2026)]
* November 30, 2026: Claude Sonnet 4.5 is retired on the Claude API, and fast mode for Claude Opus 4.8 is removed. Managed Agents that set `speed: "fast"` on Opus 4.8 need updating. [[lines 17-22](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/release-notes/overview.md?plain=1#L17-L22)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#november-30-2026)]
* November 13, 2026: the Compliance API Activity Feed records account-level activities only for members on domains your parent organization has verified. [[line 74](https://github.com/gpambrozio/ClaudeDocs/blob/173fd0aa2206e2fcb80b4cef44298fac614d06fb/docs-md/api/release-notes/overview.md?plain=1#L74)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#november-13-2026)]
