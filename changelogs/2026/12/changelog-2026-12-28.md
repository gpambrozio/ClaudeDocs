# [Claude docs changes for December 28th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/ba32988554c868cfc1cd2993d79add0bfe967353) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/ba32988554c868cfc1cd2993d79add0bfe967353)]

## Executive Summary
- Code Review and PR Steward can now have a monthly spend limit per repository, set by an Owner in Organization settings. A review skipped for hitting the limit has its own troubleshooting entry.
- The `/big-bets` section was rewritten with use cases, a clearer run flow, and a way to start a job from the results.
- The MCP OAuth docs were restructured into sign-in, sign-in again, and sign-out sections. They cover `claude mcp login`, `/mcp` and **Clear authentication**.
- Mods now guard shell commands with the Monitor tool as well as Bash. The docs show matchers of `['Bash', 'Monitor']` and an explanation of `claude plugin validate` output.
- The docs explain how to skip transcript writing (`CLAUDE_CODE_SKIP_PROMPT_HISTORY`, `--no-session-persistence`, `persistSession`) and how to delete rewound messages with `claude purge`. They also say some session files are still saved.

## New Claude Code versions

No new Claude Code versions today.

-----

## Claude Code changes

### Changed documents

#### [agent-sdk/configuration](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/configuration.md) [[Source](https://code.claude.com/docs/en/agent-sdk/configuration)]

* The `allowedTools` description now says tools outside the list stay available, with a link to the allow and deny rules. [[line 28](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/configuration.md?plain=1#L28)] [[Source](https://code.claude.com/docs/en/agent-sdk/configuration#pass-options-to-a-session)]
* The `settingSources` section was rewritten with a TypeScript and Python example that loads only project settings. It covers `settings` for per-session overrides. [[lines 79-99](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/configuration.md?plain=1#L79-L99)] [[Source](https://code.claude.com/docs/en/agent-sdk/configuration#load-settings-files)]
* `updateSettings()` is simplified. Its example shows an output style persisting for the project. [[line 196](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/configuration.md?plain=1#L196)] [[Source](https://code.claude.com/docs/en/agent-sdk/configuration#change-configuration-mid-session)]

#### [agent-sdk/hooks](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/hooks.md) [[Source](https://code.claude.com/docs/en/agent-sdk/hooks)]

* The five-step "how hooks work" explanation is replaced by a short event, matcher and callback model. It notes that shell command hooks from settings files still load by default. [[lines 24-36](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/hooks.md?plain=1#L24-L36)] [[Source](https://code.claude.com/docs/en/agent-sdk/hooks#intercept-and-control-agent-behavior-with-hooks)]
* `PostToolUse` is now described as firing when a tool call succeeds. [[line 144](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/hooks.md?plain=1#L144)] [[Source](https://code.claude.com/docs/en/agent-sdk/hooks#available-hooks)]
* The guidance on `UserPromptSubmit` hooks that spawn subagents lists two loop cases to handle. These are a background subagent reporting back and a hook calling `query()` with the same hook registered. [[lines 879-882](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/hooks.md?plain=1#L879-L882)] [[Source](https://code.claude.com/docs/en/agent-sdk/hooks#recursive-hook-loops-with-subagents)]

#### [agent-sdk/permissions](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/permissions.md) [[Source](https://code.claude.com/docs/en/agent-sdk/permissions)]

* Plan mode now says that `AskUserQuestion` calls and most edits reach `canUseTool`. Guidance on moving a plan-mode TypeScript session to `bypassPermissions` was reworked. [[lines 334-360](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/permissions.md?plain=1#L334-L360)] [[Source](https://code.claude.com/docs/en/agent-sdk/permissions#plan-mode-plan)]
* The `bypassPermissions` warning clarifies that tools not in `allowed_tools` are approved too. It also clarifies which `ask` rules still apply. [[lines 323-327](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/permissions.md?plain=1#L323-L327)] [[Source](https://code.claude.com/docs/en/agent-sdk/permissions#bypass-permissions-mode-bypasspermissions)]

#### [agent-sdk/sessions](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/sessions.md) [[Source](https://code.claude.com/docs/en/agent-sdk/sessions)]

* Skipping the local transcript is now described with `persistSession: false` in TypeScript or the `CLAUDE_CODE_SKIP_PROMPT_HISTORY` variable. [[lines 31-42](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/sessions.md?plain=1#L31-L42)] [[Source](https://code.claude.com/docs/en/agent-sdk/sessions#choose-an-approach)]

#### [agent-sdk/typescript](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/typescript.md) [[Source](https://code.claude.com/docs/en/agent-sdk/typescript)]

* `persistSession: false` skips writing a transcript, and some session files are still saved. [[line 613](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L613)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#options)]
* The `fastMode` setting update now says it can apply sooner when turned off. [[line 810](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L810)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#applyflagsettings)]
* The sandbox startup failure note now lists the `result` message fields (`subtype`, `errors`). It advises wrapping the loop in a try block because `query()` throws after yielding the error. [[lines 6359-6366](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L6359-L6366)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#sandboxsettings)]

#### [checkpointing](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/checkpointing.md) [[Source](https://code.claude.com/docs/en/checkpointing)]

* A new "Delete rewound messages" section says rewound messages stay in the transcript until the retention sweep deletes them. It points to `claude purge` for deleting a project's transcripts and prompt history. [[lines 57-62](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/checkpointing.md?plain=1#L57-L62)] [[Source](https://code.claude.com/docs/en/checkpointing#delete-rewound-messages)]

#### [claude-code-on-the-web](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/claude-code-on-the-web.md) [[Source](https://code.claude.com/docs/en/claude-code-on-the-web)]

* The `/big-bets` section was restructured. It now has example scenarios (a growing cost, lost revenue, an unreachable goal, an idea) and a "Run `/big-bets`" section. [[lines 448-475](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L448-L475)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#find-high-value-work-with-big-bets)]
* A new section explains how to start a job from the results by replying with the job's number. [[line 479](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L479)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#start-a-job-from-the-big-bets-results)]
* The "organization doesn't allow this upload" error is now its own troubleshooting section. [[line 529](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/claude-code-on-the-web.md?plain=1#L529)] [[Source](https://code.claude.com/docs/en/claude-code-on-the-web#your-organization-doesnt-allow-this-upload)]

#### [claude-directory](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/claude-directory.md) [[Source](https://code.claude.com/docs/en/claude-directory)]

* The options for skipping transcripts are now listed per mode: the env var, `--no-session-persistence` for `-p`, and `persistSession` for the TypeScript SDK. Some files, such as debug logs, are still saved. [[lines 417-420](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/claude-directory.md?plain=1#L417-L420)] [[Source](https://code.claude.com/docs/en/claude-directory#plaintext-storage)]

#### [claude-projects](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/claude-projects.md) [[Source](https://code.claude.com/docs/en/claude-projects)]

* The Projects availability text changed: the waitlist link is gone, and the docs now point to `claude.ai/code/projects/browse` to create a project. [[lines 23-113](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/claude-projects.md?plain=1#L23-L113)] [[Source](https://code.claude.com/docs/en/claude-projects#let-claude-coordinate-ongoing-work-with-projects)]

#### [cli-reference](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/cli-reference.md) [[Source](https://code.claude.com/docs/en/cli-reference)]

* `--no-session-persistence` now says it skips writing the transcript in print mode, and some session files are still saved. [[line 126](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/cli-reference.md?plain=1#L126)] [[Source](https://code.claude.com/docs/en/cli-reference#cli-flags)]

#### [code-review-costs](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/code-review-costs.md) [[Source](https://code.claude.com/docs/en/code-review-costs)]

* A new "Set a monthly spend limit for a repository" section covers setting a limit in Organization settings > Claude Ship. Code Review and PR Steward have separate limits, and a default limit can apply to all repositories. Code Review skips paid reviews once too little budget is left. PR Steward pauses or stops, and can spend past the limit first. [[lines 72-96](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/code-review-costs.md?plain=1#L72-L96)] [[Source](https://code.claude.com/docs/en/code-review-costs#set-a-monthly-spend-limit-for-a-repository)]

#### [code-review-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/code-review-troubleshooting.md) [[Source](https://code.claude.com/docs/en/code-review-troubleshooting)]

* A new skipped-review reason was added: "monthly spend limit for this repository is used up". [[line 62](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/code-review-troubleshooting.md?plain=1#L62)] [[Source](https://code.claude.com/docs/en/code-review-troubleshooting#review-didnt-run-and-the-pr-shows-a-budget-message)]

#### [fast-mode](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/fast-mode.md) [[Source](https://code.claude.com/docs/en/fast-mode)]

* The section on using `/fast` while Claude is working now spells out three cases. Turning fast mode off applies from the next request, including to subagents and in-process teammates. Turning it on applies from the next turn. Turning it back on during a fast turn takes effect from the next request. [[lines 66-73](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/fast-mode.md?plain=1#L66-L73)] [[Source](https://code.claude.com/docs/en/fast-mode#toggle-fast-mode-while-claude-is-working)]

#### [interactive-mode](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/interactive-mode.md) [[Source](https://code.claude.com/docs/en/interactive-mode)]

* The `/fast` entry in the list of commands that run immediately now matches the new behavior, where turning it off can apply sooner. [[line 407](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/interactive-mode.md?plain=1#L407)] [[Source](https://code.claude.com/docs/en/interactive-mode#when-claude-code-sends-what-you-queued)]

#### [managed-settings](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/managed-settings.md) [[Source](https://code.claude.com/docs/en/managed-settings)]

* The `/status` verification must be run in the Claude Code CLI in a terminal. The docs show example output (`Setting sources: Enterprise managed settings (file)`). [[lines 60-68](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/managed-settings.md?plain=1#L60-L68)] [[Source](https://code.claude.com/docs/en/managed-settings#deploy-a-managed-settings-file)]
* A new troubleshooting step says to run `claude doctor` on v2.1.248 or later to see the server-managed settings fetch outcome. [[lines 362-366](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/managed-settings.md?plain=1#L362-L366)] [[Source](https://code.claude.com/docs/en/managed-settings#read-the-source-in-status)]

#### [mcp](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* The OAuth authentication section was reorganized with a sign-in section (`/mcp` or `claude mcp login <name>`), a Sentry example, "Sign in again after a server rejects your token", and "Sign out of an MCP server". The sign-out section covers **Clear authentication** and revocation. [[lines 1086-1165](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/mcp.md?plain=1#L1086-L1165)] [[Source](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers)]
* When a server rejects a configured `Authorization` header, the docs now give fixes: check the token, check `${VAR}` references that read as empty, or remove the header to use OAuth. [[lines 1092-1100](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/mcp.md?plain=1#L1092-L1100)] [[Source](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers)]
* Cloud connectors that need authorizing again are reconnected at claude.ai/customize/connectors. [[line 1100](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/mcp.md?plain=1#L1100)] [[Source](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers)]

#### [monitoring-usage](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/monitoring-usage.md) [[Source](https://code.claude.com/docs/en/monitoring-usage)]

* The custom attributes section was reworked. It has a new "Format custom attributes" subsection, and the examples now use `%20` percent-encoding for spaces instead of underscores. It also says attributes go in the OTLP resource block and on datapoints. [[lines 477-525](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/monitoring-usage.md?plain=1#L477-L525)] [[Source](https://code.claude.com/docs/en/monitoring-usage#multi-team-organization-support)]
* The list of `otelHeadersHelper` failure notifications was replaced by a link to troubleshooting. [[line 469](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/monitoring-usage.md?plain=1#L469)] [[Source](https://code.claude.com/docs/en/monitoring-usage#script-requirements)]

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* Desktop sets `OTEL_RESOURCE_ATTRIBUTES` and `OTEL_SERVICE_NAME` itself in local sessions, which is now documented with a link to the monitoring docs. The `API_TIMEOUT_MS` workaround guidance was expanded. [[lines 1145-1147](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/desktop.md?plain=1#L1145-L1147)] [[Source](https://code.claude.com/docs/en/desktop#environment-variables-desktop-sets-itself)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* The auto mode classifier can approve or block some critical-path `rm` commands whose target can't be checked in advance. This applies in cloud sessions, on macOS, Linux or WSL (v2.1.340+), in Git Bash on Windows (v2.1.358+), and in Desktop on 3P. [[lines 1023-1029](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/permission-modes.md?plain=1#L1023-L1029)] [[Source](https://code.claude.com/docs/en/permission-modes#critical-path-removals-in-each-permission-mode)]

#### [plugins/mods/create](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/mods/create.md) [[Source](https://code.claude.com/docs/en/plugins/mods/create)]

* The "write a mod" flow was reorganized into five steps (ask, approve files, turn on, check, try). When Claude Code asks about turning on mods, **Not now** means the mods load without asking the next time the session starts. [[lines 32-61](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/mods/create.md?plain=1#L32-L61)] [[Source](https://code.claude.com/docs/en/plugins/mods/create#ask-claude-for-a-mod)]
* The `claude plugin validate` output is now explained in a table (`hooks:`, `calls:`, `env reads:`, `state reads:`, and the new `gating hook` line, which warns about a missing `.catch`). [[lines 309-320](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/mods/create.md?plain=1#L309-L320)] [[Source](https://code.claude.com/docs/en/plugins/mods/create#check-what-claude-code-reads-from-your-mod)]
* The rules for passing `$` to functions are now a list. Passing it to a method or to a function defined inside the hook fails validation. [[lines 334-341](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/mods/create.md?plain=1#L334-L341)] [[Source](https://code.claude.com/docs/en/plugins/mods/create#pass-to-your-functions)]
* Anthropic's directory accepts a mod only from a Verified organization. `claude plugin validate` fails reserved plugin names. [[lines 404-406](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/mods/create.md?plain=1#L404-L406)] [[Source](https://code.claude.com/docs/en/plugins/mods/create#share-your-mod)]

#### [plugins/mods/events](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/mods/events.md) [[Source](https://code.claude.com/docs/en/plugins/mods/events)]

* To block a shell command, a hook's matcher must list both the Bash and Monitor tools, because Claude can run shell commands with either. The examples use `tool: ['Bash', 'Monitor']` and `e.command ?? ''`, since a Monitor call that watches a WebSocket has no command. [[lines 124-141](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/mods/events.md?plain=1#L124-L141)] [[Source](https://code.claude.com/docs/en/plugins/mods/events#guard-or-change-a-tool-call)]
* The `tool.check` and `.catch` fail-closed examples were updated the same way. [[lines 228-234](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/mods/events.md?plain=1#L228-L234)] [[Source](https://code.claude.com/docs/en/plugins/mods/events#approve-or-refuse-a-tool-call-before-the-user-is-asked)]

#### [plugins/org](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/org.md) [[Source](https://code.claude.com/docs/en/plugins/org)]

* The intro now links to a control matrix of policy keys. The release-channel section was restructured around three delivery mechanisms (endpoint-managed settings, Claude apps gateway, server-managed settings). [[lines 19-391](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/plugins/org.md?plain=1#L19-L391)] [[Source](https://code.claude.com/docs/en/plugins/org#manage-claude-code-plugins-for-your-organization)]

#### [tools-reference](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/tools-reference.md) [[Source](https://code.claude.com/docs/en/tools-reference)]

* The Bash timeout and output-limit docs were rewritten. `BASH_DEFAULT_TIMEOUT_MS` and `BASH_MAX_TIMEOUT_MS` are described more clearly, and the PowerShell tool follows the same timeouts. A list of commands whose exit code 1 counts as valid was added. [[lines 185-212](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/tools-reference.md?plain=1#L185-L212)] [[Source](https://code.claude.com/docs/en/tools-reference#timeout-and-output-limits)]
* `bashOutputMaxChars` and `BASH_MAX_OUTPUT_LENGTH` are now documented as the valid-result and failure controls. If both are set, `bashOutputMaxChars` wins. [[lines 210-218](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/tools-reference.md?plain=1#L210-L218)] [[Source](https://code.claude.com/docs/en/tools-reference#output-limits)]
* A troubleshooting note says `grep` in Claude's shell is the embedded `ugrep`, which skips binary and gitignored files. Claude can use `command grep -ra` to run the system `grep`. [[lines 398-402](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/tools-reference.md?plain=1#L398-L402)] [[Source](https://code.claude.com/docs/en/tools-reference#grep-tool-behavior)]
* Denying Bash turns off PowerShell, and the docs now say what each kind of Bash deny rule disables (scoped rule versus bare `Bash`). [[lines 533-546](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/tools-reference.md?plain=1#L533-L546)] [[Source](https://code.claude.com/docs/en/tools-reference#bash-deny-rules-also-turn-off-the-powershell-tool)]
* The Read tool section was split into Read images, Read PDFs (with poppler install commands), and Read Jupyter notebooks. [[lines 586-606](https://github.com/gpambrozio/ClaudeDocs/blob/ba32988554c868cfc1cd2993d79add0bfe967353/docs-md/claude-code/tools-reference.md?plain=1#L586-L606)] [[Source](https://code.claude.com/docs/en/tools-reference#read-tool-behavior)]

-----

## API changes

No API documentation changes today.
