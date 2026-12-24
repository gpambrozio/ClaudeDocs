# [Claude docs changes for December 24th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/4e3cb10ccc7435b034c040e363d271bb404a7c47) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/4e3cb10ccc7435b034c040e363d271bb404a7c47)]

## Executive Summary
- The Messages API beta documents a new `resumption` feature (beta `resumption-2026-10-08`). Responses that stop at `max_tokens`, the server timeout, `pause_turn` or a refusal can return a token, so the turn can be continued or handed to another model.
- A new `server_timeout_minutes` request parameter (15–60, default 60) sets how long the server works on a request. With `resumption` enabled, a timeout ends with `stop_reason: "server_timeout"` instead of an error.
- The API error reference adds Access Transparency, human review exemption, storage approval and authorization check errors, plus a set of `resumption_*` errors.
- Claude Code 2.1.358 improves Windows auto mode. It now checks `rm` commands in Git Bash whose target isn't written out, such as `cd out && rm -rf *`.
- The headless docs now describe how long `claude -p` keeps waiting for background work. The auto mode docs now say what blocked actions look like in the desktop app and the terminal.

## New Claude Code versions

### [2.1.358](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/versions/2.1.358.md)

#### Existing feature improvements

* Windows: auto mode now checks an `rm` in Git Bash whose target isn't written out, such as `cd out && rm -rf *`. Before, it asked or refused.

-----

## Claude Code changes

### Changed documents

#### [auto-mode-config](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/auto-mode-config.md) [[Source](https://code.claude.com/docs/en/auto-mode-config)]

* The note for blocked actions in the desktop app changed. It no longer says the app has no **Recently blocked** tab. It now says you can name the action and its specifics in your next message to let Claude retry it. [[line 381](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/auto-mode-config.md?plain=1#L381)] [[Source](https://code.claude.com/docs/en/auto-mode-config#review-denials)]
* The **Recently blocked** tab in `/permissions` is now described as a terminal option for approving blocked actions. [[lines 383-418](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/auto-mode-config.md?plain=1#L383-L418)] [[Source](https://code.claude.com/docs/en/auto-mode-config#review-denials)]

#### [claude-projects](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/claude-projects.md) [[Source](https://code.claude.com/docs/en/claude-projects)]

* The menu path to continue a session in a project is now **Move > Continue in project**. [[line 149](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/claude-projects.md?plain=1#L149)] [[Source](https://code.claude.com/docs/en/claude-projects#start-from-an-existing-session)]

#### [cli-reference](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/cli-reference.md) [[Source](https://code.claude.com/docs/en/cli-reference)]

* `--strict-mcp-config` can still load the built-in `claude-artifacts` server that Claude uses to publish artifacts, unless artifacts are turned off for the session. [[line 146](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/cli-reference.md?plain=1#L146)] [[Source](https://code.claude.com/docs/en/cli-reference#cli-flags)]

#### [desktop-ios-simulator](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/desktop-ios-simulator.md) [[Source](https://code.claude.com/docs/en/desktop-ios-simulator)]

* Added a data note. When you give Claude access to a device, Claude can receive screenshots of it and app debugging data, such as the text of on-screen elements. [[lines 153-154](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/desktop-ios-simulator.md?plain=1#L153-L154)] [[Source](https://code.claude.com/docs/en/desktop-ios-simulator#grant-claude-access-to-a-device)]

#### [github-actions](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/github-actions.md) [[Source](https://code.claude.com/docs/en/github-actions)]

* For a secret shared across repositories, use a Console API key that outlives its creator, such as a service account key scoped to one workspace. Avoid OAuth tokens, which are tied to one person's subscription. [[line 132](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/github-actions.md?plain=1#L132)] [[Source](https://code.claude.com/docs/en/github-actions#set-up-for-an-organization)]

#### [headless](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/headless.md) [[Source](https://code.claude.com/docs/en/headless)]

* Rewrote the explanation of the 10-minute background-work cap in `claude -p`. The cap now runs from Claude's most recent turn. It can be exceeded while a self-paced `/loop` wakeup is pending or a background command is running. [[line 91](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/headless.md?plain=1#L91)] [[Source](https://code.claude.com/docs/en/headless#background-tasks-at-exit)]
* Pending wakeups are awaited with the default `--input-format text`. To cap other background work while a wakeup is pending, set `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` explicitly. [[line 98](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/headless.md?plain=1#L98)] [[Source](https://code.claude.com/docs/en/headless#background-tasks-at-exit)]

#### [remote-control](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/remote-control.md) [[Source](https://code.claude.com/docs/en/remote-control)]

* `/ultrareview` can now be started from Remote Control generally (v2.1.345+ with feature-flag fetching on), not only from the mobile app. [[line 425](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/remote-control.md?plain=1#L425)] [[Source](https://code.claude.com/docs/en/remote-control#limitations)]

#### [routines](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/routines.md) [[Source](https://code.claude.com/docs/en/routines)]

* Softened the wording on routine runs and permission prompts. A run can still stop and wait for an answer, and repeated auto mode blocks can now cause a prompt. [[lines 410-413](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/claude-code/routines.md?plain=1#L410-L413)] [[Source](https://code.claude.com/docs/en/routines#permission-prompts-during-a-run)]

-----

## API changes

### Changed documents

#### [$shared](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/$shared.md) [[Source](https://platform.claude.com/docs/en/api/$shared)]

* Added error types for Access Transparency (`access_transparency_not_approved`, `access_transparency_required`) and `human_review_exemption_not_approved`. [[line 12](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/$shared.md?plain=1#L12)] [[Source](https://platform.claude.com/docs/en/api/$shared#access-transparency-not-approved-error-details)]
* Added `authorization_check_inconclusive` (503, retrying won't help) and `authorization_check_unavailable` (503, retry after `Retry-After`). `storage_not_approved` is now a non-beta error too. [[line 56](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/$shared.md?plain=1#L56)] [[Source](https://platform.claude.com/docs/en/api/$shared#authorization-check-inconclusive-error-details)]
* Added resumption errors: `resumption_request_changed`, `resumption_token_invalid`, `resumption_token_required`, `resumption_token_unusable` and `resumption_token_check_unavailable`. [[lines 776-806](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/$shared.md?plain=1#L776-L806)] [[Source](https://platform.claude.com/docs/en/api/$shared#error-details)]

#### [beta/messages](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/beta/messages.md) [[Source](https://platform.claude.com/docs/en/api/beta/messages)]

* Added the beta header `resumption-2026-10-08`. [[line 142](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/beta/messages.md?plain=1#L142)] [[Source](https://platform.claude.com/docs/en/api/beta/messages#headers)]
* Added the `resumption` request parameter (`enabled` with an optional `token`, or `disabled`). When enabled, a response that stops at `max_tokens`, the server timeout, `pause_turn` or a refusal leaves out incomplete blocks and reports whether a token can continue the turn. After a refusal, the token is for another model. [[line 4094](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/beta/messages.md?plain=1#L4094)] [[Source](https://platform.claude.com/docs/en/api/beta/messages#body-parameters)]
* Added `server_timeout_minutes` (15–60, default 60). With `resumption` on, a timeout ends with `stop_reason: "server_timeout"` instead of a `timeout_error`. [[line 4114](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/beta/messages.md?plain=1#L4114)] [[Source](https://platform.claude.com/docs/en/api/beta/messages#body-parameters)]
* `stop_details` is now a union, `BetaStopDetails`. It adds pause (`pause_turn`), `max_tokens` and server-timeout variants, each with a `resumption` field holding a token that is valid for 24 hours. The refusal variant gains a `resumption` field. [[line 7756](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/beta/messages.md?plain=1#L7756)] [[Source](https://platform.claude.com/docs/en/api/beta/messages#returns)]

#### [beta/messages/batches](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/beta/messages/batches.md) [[Source](https://platform.claude.com/docs/en/api/beta/messages/batches)]

* Same `resumption` beta header and `stop_details` union as in beta/messages.

#### [beta/compliance/review/items](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/beta/compliance/review/items.md) [[Source](https://platform.claude.com/docs/en/api/beta/compliance/review/items)]

* Message objects in review items use the new `BetaStopDetails` union and the `resumption` beta header.

#### [beta/agents, beta/environments, beta/memory_stores, beta/files and other Managed Agents beta pages](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/beta/agents.md) [[Source](https://platform.claude.com/docs/en/api/beta/agents)]

* The `resumption-2026-10-08` beta header is now listed in the accepted `anthropic-beta` values across the beta endpoints. This covers agents, deployments, dreams, environments, files, memory stores, sessions and the Bedrock variants.

#### [typescript/messages](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/typescript/messages.md) [[Source](https://platform.claude.com/docs/en/api/typescript/messages)]

* Added TypeScript SDK error classes `AccessTransparencyNotApprovedError`, `HumanReviewExemptionNotApprovedError`, `StorageNotApprovedError`, `AuthorizationCheckInconclusiveError` and `AuthorizationCheckUnavailableError`. [[line 20](https://github.com/gpambrozio/ClaudeDocs/blob/4e3cb10ccc7435b034c040e363d271bb404a7c47/docs-md/api/api/typescript/messages.md?plain=1#L20)] [[Source](https://platform.claude.com/docs/en/api/typescript/messages#create-a-message)]
