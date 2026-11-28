# [Claude docs changes for November 28th 2026](https://github.com/gpambrozio/ClaudeDocs/tree/59cd500c2f1b0fd215c6d723308c1eae924b14dd) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/59cd500c2f1b0fd215c6d723308c1eae924b14dd)]

## Executive Summary
- `/design-sync` now publishes a React design system to claude.ai as a Design System artifact, and a new section in the artifacts doc covers it.
- Sonnet 4.5 retires on Google Cloud's Agent Platform and Microsoft Foundry on November 30, 2026. From v2.1.332 the `sonnet` alias resolves to Sonnet 5.5 there, and to Sonnet 5 on Mantle alone.
- Claude Desktop managed settings: `sshHostAllowlist`, `disableDesktopLocalSessions` and `disableSshSavedPasswords` should now be set in both server-managed settings and on each computer. A `model` key now sets the starting model for new sessions.
- Claude Desktop remote sessions keep working better while Desktop is disconnected: folder restrictions, file edits and workflows are covered (needs v6.6395.0 or later for folder restrictions), and the SSH timeout rules were revised.
- The Agent SDK adds an `unanswered` flag so apps can mark a skipped `AskUserQuestion` question.

## New Claude Code versions

No new version files in this update.

-----

## Claude Code changes

### New Documents

None.

### Changed documents

#### [agent-sdk/typescript](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/agent-sdk/typescript.md) [[Source](https://code.claude.com/docs/en/agent-sdk/typescript)]

* New `ask_user_question_unanswered_v1` capability. Claude Code v2.1.312 or later advertises it. [[line 2172](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L2172)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#sdksystemmessage)]
* `AskUserQuestion` can now mark a skipped question as `unanswered` in `updatedInput.annotations`. Use it only when the capability is advertised. The doc includes an example `canUseTool` return value. [[lines 3408-3422](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/agent-sdk/typescript.md?plain=1#L3408-L3422)] [[Source](https://code.claude.com/docs/en/agent-sdk/typescript#askuserquestion)]

#### [agent-view](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/agent-view.md) [[Source](https://code.claude.com/docs/en/agent-view)]

* Added the `Ctrl+D` shortcut. It deletes the character after the cursor. On v2.1.311 or later, pressing it twice on an empty dispatch input exits. [[line 377](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/agent-view.md?plain=1#L377)] [[Source](https://code.claude.com/docs/en/agent-view#keyboard-shortcuts)]

#### [amazon-bedrock](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/amazon-bedrock.md) [[Source](https://code.claude.com/docs/en/amazon-bedrock)]

* In a session that uses only Mantle, the `sonnet` alias resolves to Sonnet 5. The small/fast model default of Sonnet 4.5 is now stated as applying to the Invoke API. [[lines 233-270](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/amazon-bedrock.md?plain=1#L233-L270)] [[Source](https://code.claude.com/docs/en/amazon-bedrock#4-pin-model-versions)]

#### [artifacts](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/artifacts.md) [[Source](https://code.claude.com/docs/en/artifacts)]

* New section "Sync a design system from your repository". It covers running `/design-sync`, which creates a private Design System artifact. A first sync can take hours on a large repository. Committing `.design-sync/artifact.json` lets teammates update the same artifact, and on Team and Enterprise plans they need editor access. [[lines 352-403](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/artifacts.md?plain=1#L352-L403)] [[Source](https://code.claude.com/docs/en/artifacts#sync-a-design-system-from-your-repository)]

#### [code-review-pull-requests](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/code-review-pull-requests.md) [[Source](https://code.claude.com/docs/en/code-review-pull-requests)]

* When you change the trigger phrase, also replace `@claude` in the GitHub Action workflow's `if` condition. [[line 171](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/code-review-pull-requests.md?plain=1#L171)] [[Source](https://code.claude.com/docs/en/code-review-pull-requests#use-code-review-alongside-the-claude-code-github-action)]

#### [commands](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/commands.md) [[Source](https://code.claude.com/docs/en/commands)]

* `/design-sync` now publishes to claude.ai as a Design System artifact, not to the standalone Claude Design site. [[line 79](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/commands.md?plain=1#L79)] [[Source](https://code.claude.com/docs/en/commands#all-commands)]

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* The SSH connect timeout table was rewritten. The 90-second second try now needs the OpenSSH client, Desktop v4.4212.0 or later for a new session, and v4.23118.0 or later for a message or retry. [[lines 1290-1295](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L1290-L1295)] [[Source](https://code.claude.com/docs/en/desktop#raise-the-ssh-connection-timeout)]
* MCP servers from `claude_desktop_config.json` can be used while Desktop is disconnected if you connect through the OpenSSH client with v6.6395.0 or later. [[line 1350](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L1350)] [[Source](https://code.claude.com/docs/en/desktop#windows-remote-machines)]
* Added a check for file work and workflows while Desktop is disconnected. [[line 1395](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L1395)] [[Source](https://code.claude.com/docs/en/desktop#prepare-a-long-task)]
* Folder-restricted file reads, searches and edits keep working while disconnected on Linux or macOS remotes with v6.6395.0 or later. Otherwise they wait up to 10 minutes and then fail. [[lines 1411-1413](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L1411-L1413)] [[Source](https://code.claude.com/docs/en/desktop#limits-while-desktop-is-disconnected)]
* Workflows while disconnected: approve one before the long task, then open a new session. This doesn't work under folder restrictions, behind a corporate launcher, or before v5.11492.0. [[lines 1415-1419](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L1415-L1419)] [[Source](https://code.claude.com/docs/en/desktop#limits-while-desktop-is-disconnected)]
* `sshHostAllowlist` guidance changed. With server-managed settings, set the same list in both places. [[lines 1952-1954](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L1952-L1954)] [[Source](https://code.claude.com/docs/en/desktop#restrict-which-ssh-hosts-users-can-connect-to)]
* The managed keys table now lists `model`, which sets the model new local sessions start on. [[line 2074](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L2074)] [[Source](https://code.claude.com/docs/en/desktop#managed-settings)]
* New section "Keys that apply from server-managed settings and managed settings on a computer". It explains how `sshHostAllowlist`, `disableDesktopLocalSessions` and `disableSshSavedPasswords` combine, and which SSH host allowlists apply. [[lines 2106-2143](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L2106-L2143)] [[Source](https://code.claude.com/docs/en/desktop#keys-that-apply-from-server-managed-settings-and-managed-settings-on-a-computer)]
* New section "Set the model that new sessions start on". It describes the "Set by admin" label and how to stop setting the starting model. [[lines 2144-2150](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/desktop.md?plain=1#L2144-L2150)] [[Source](https://code.claude.com/docs/en/desktop#deploy-skills-for-all-users)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* Turning off fetching now also stops `/design-sync` from publishing a design system as an artifact. [[line 609](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/env-vars.md?plain=1#L609)] [[Source](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Added entries for these messages:
  * `Auto mode fell back to billed classifier requests`
  * `Could not load Azure credentials`
  * the session-compaction notice for cloud sessions
  * mod hook errors
  * the `pkill` and working-directory refusals
  * the Write-in-one-call warning
  * the policy-unreadable error [[lines 40-556](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/errors.md?plain=1#L40)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* The model errors now suggest aliases only on the Anthropic API. On third-party providers, pin a current model version. [[line 2820](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/errors.md?plain=1#L2820)] [[Source](https://code.claude.com/docs/en/errors#theres-an-issue-with-the-selected-model)]
* The `pkill` refusal is Linux-only. Before v2.1.214 the command ran. [[line 5090](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/errors.md?plain=1#L5090)] [[Source](https://code.claude.com/docs/en/errors#pkill-pattern-matches-the-claude-code-process)]
* The missing-agent warning on resume is not shown for `--input-format stream-json` sessions. [[line 5732](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/errors.md?plain=1#L5732)] [[Source](https://code.claude.com/docs/en/errors#session-agent-no-longer-available)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* Alias defaults per provider updated. Bedrock stays on Sonnet 4.5. Mantle alone gets Sonnet 5. Google Cloud's Agent Platform and Foundry get Opus 5.5 and Sonnet 5.5. Foundry's default is now Sonnet 5.5. [[lines 45-47](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/model-config.md?plain=1#L45-L47)] [[Source](https://code.claude.com/docs/en/model-config#model-aliases)]
* A prefix-matched `availableModels` entry for `claude-sonnet-5` also lets an unpinned `sonnet` run Sonnet 5.5, from v2.1.332. [[line 264](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/model-config.md?plain=1#L264)] [[Source](https://code.claude.com/docs/en/model-config#restrict-model-selection)]
* The organization default model override clarification now applies to terminal sessions. [[line 461](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/model-config.md?plain=1#L461)] [[Source](https://code.claude.com/docs/en/model-config#organization-default-model)]
* Migration notice: Sonnet 4.5 retires on Google Cloud's Agent Platform and Foundry on November 30, 2026. [[lines 1031-1038](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/model-config.md?plain=1#L1031-L1038)] [[Source](https://code.claude.com/docs/en/model-config#pin-models-for-third-party-deployments)]
* Added v2.1.332 to the alias change history. [[line 1175](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/model-config.md?plain=1#L1175)] [[Source](https://code.claude.com/docs/en/model-config#version-history)]

#### [plugins/mods/events](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/plugins/mods/events.md) [[Source](https://code.claude.com/docs/en/plugins/mods/events)]

* To change a `/command`'s arguments, return `next({ ...e, args })` from a `command.run` hook. `prompt.submit` hooks that rewrite `text` should skip when `e.command` is set. [[line 285](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/plugins/mods/events.md?plain=1#L285)] [[Source](https://code.claude.com/docs/en/plugins/mods/events#rewrite-or-add-to-a-prompt)]

#### [plugins/org](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/plugins/org.md) [[Source](https://code.claude.com/docs/en/plugins/org)]

* Marketplace examples now set `autoUpdate: true`. [[line 288](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/plugins/org.md?plain=1#L288)] [[Source](https://code.claude.com/docs/en/plugins/org#allow-the-official-marketplace-and-your-own)]

#### [sessions](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/sessions.md) [[Source](https://code.claude.com/docs/en/sessions)]

* Removed the bullet saying a session started with `--agent` resumes as that agent. [[line 47](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/sessions.md?plain=1#L47)] [[Source](https://code.claude.com/docs/en/sessions#what-a-resumed-session-restores)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* `disableDesktopLocalSessions` and `sshHostAllowlist` now say that with server-managed settings you should set them there and on each computer. With a third-party provider, SSH sessions are off by default. [[lines 4981-5174](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/settings-reference.md?plain=1#L4981-L5174)] [[Source](https://code.claude.com/docs/en/settings-reference#disabledesktoplocalsessions)]
* New "Keys that only Claude Desktop uses" section. Desktop reads these keys without running the settings helper. [[line 5832](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/settings-reference.md?plain=1#L5832)] [[Source](https://code.claude.com/docs/en/settings-reference#keys-that-only-claude-desktop-uses)]

#### [sub-agents](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/sub-agents.md) [[Source](https://code.claude.com/docs/en/sub-agents)]

* `--agent` also accepts a built-in subagent such as `Explore`. The text on the choice persisting across resume was removed. [[line 910](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/sub-agents.md?plain=1#L910)] [[Source](https://code.claude.com/docs/en/sub-agents#invoke-subagents-explicitly)]
* The `SendMessage` resume behavior is now scoped to interactive terminal sessions. [[line 1171](https://github.com/gpambrozio/ClaudeDocs/blob/59cd500c2f1b0fd215c6d723308c1eae924b14dd/docs-md/claude-code/sub-agents.md?plain=1#L1171)] [[Source](https://code.claude.com/docs/en/sub-agents#resume-subagents)]

-----

## API changes

No API documentation changes in this update.
