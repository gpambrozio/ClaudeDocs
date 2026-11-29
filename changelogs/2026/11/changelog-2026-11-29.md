# [Claude docs changes for November 29th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/3094daa1cf8f174ecc3956ac37112d9abb1fcbad) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/3094daa1cf8f174ecc3956ac37112d9abb1fcbad)]

## Executive Summary
- Mods gained a persistent `$.store` key-value store, a way to drop prompts from `prompt.submit` hooks, and documented backdrop `Svg` limits for the Desktop app.
- The Desktop app docs have a new troubleshooting table for SSH session errors, and side chats now work in local, SSH, WSL, and cloud sessions.
- Fable usage-credits behavior is documented in more detail: what happens when the consent prompt goes unanswered, and how scheduled tasks and routines are skipped or turned off when a model needs credits.
- Code Review and Approvals docs were reworked to explain when a push keeps an earlier result, how `@claude review` works, and how stale approvals are dismissed.
- Worktree docs now cover cleanup at exit, resuming a session in its worktree, and subagent worktree handling.

## New Claude Code versions

No new versions today.

-----

## Claude Code changes

### New Documents

None.

### Changed documents

#### [agent-sdk/hosting](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/agent-sdk/hosting.md) [[Source](https://code.claude.com/docs/en/agent-sdk/hosting)]

* When tenants share a container and you pass a `SessionStore`, give each tenant its own storage location, such as a separate key prefix. [[line 268](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/agent-sdk/hosting.md?plain=1#L268)] [[Source](https://code.claude.com/docs/en/agent-sdk/hosting#multi-tenant-isolation)]

#### [approvals-pull-requests](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/approvals-pull-requests.md) [[Source](https://code.claude.com/docs/en/approvals-pull-requests)]

* To see the "Claude's approval still stands; dismiss it" status less often, ask a repo admin to turn on "Dismiss stale pull request approvals when new commits are pushed". People may then need to approve again. [[line 37](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/approvals-pull-requests.md?plain=1#L37)] [[Source](https://code.claude.com/docs/en/approvals-pull-requests#approvals-waits-for-people)]

#### [auto-mode-config](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/auto-mode-config.md) [[Source](https://code.claude.com/docs/en/auto-mode-config)]

* Added `[Sensitive Information Leakage]` to the list of classifier denial names. [[line 418](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/auto-mode-config.md?plain=1#L418)] [[Source](https://code.claude.com/docs/en/auto-mode-config#fix-destructive-or-unwanted-actions-and-other-policy-denials)]

#### [checkpointing](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/checkpointing.md) [[Source](https://code.claude.com/docs/en/checkpointing)]

* Clarified that the two code restore options appear only when the selected checkpoint has tracked file changes. [[line 37](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/checkpointing.md?plain=1#L37)] [[Source](https://code.claude.com/docs/en/checkpointing#rewind-and-summarize)]
* New "External changes can be lost" section. Restoring code can discard changes you or another session made to a file Claude edited. Commit or copy the file first. [[lines 83-85](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/checkpointing.md?plain=1#L83-L85)] [[Source](https://code.claude.com/docs/en/checkpointing#external-changes-can-be-lost)]

#### [claude-projects](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/claude-projects.md) [[Source](https://code.claude.com/docs/en/claude-projects)]

* Added how to enable "Let your phone and claude.ai start sessions here" in the desktop app. [[line 254](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/claude-projects.md?plain=1#L254)] [[Source](https://code.claude.com/docs/en/claude-projects#run-a-thread-on-your-own-computer)]
* New step: allow the folder if Claude asks. This includes a warning that two threads in one folder can overwrite each other, and a suggestion to use the Worktree option. [[lines 263-267](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/claude-projects.md?plain=1#L263-L267)] [[Source](https://code.claude.com/docs/en/claude-projects#run-a-thread-on-your-own-computer)]
* Added a troubleshooting check for the desktop app setting. [[line 498](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/claude-projects.md?plain=1#L498)] [[Source](https://code.claude.com/docs/en/claude-projects#lost-contact-with-your-folder)]

#### [code-mode](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-mode.md) [[Source](https://code.claude.com/docs/en/code-mode)]

* Documented the first-session confirmation prompt, and what the on and off status lines look like. If Code Mode is off, exit and restart Claude Code to turn it on. [[lines 101-117](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-mode.md?plain=1#L101-L117)] [[Source](https://code.claude.com/docs/en/code-mode#try-code-mode)]

#### [code-review-pull-requests](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-review-pull-requests.md) [[Source](https://code.claude.com/docs/en/code-review-pull-requests)]

* A review alone doesn't approve or block a PR. A Claude Approvals policy can use its result. [[line 7](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-review-pull-requests.md?plain=1#L7)] [[Source](https://code.claude.com/docs/en/code-review-pull-requests#read-and-request-reviews-on-a-pull-request)]
* Reworked the severity table (Nit, Pre-existing). [[lines 20-21](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-review-pull-requests.md?plain=1#L20-L21)] [[Source](https://code.claude.com/docs/en/code-review-pull-requests#severity-levels)]
* Clarified how to clear findings: resolving a thread may not count toward a Claude Approvals check, and replies are read by the next review. `@claude review` requests a new review. You can merge with open findings unless branch protection requires conversation resolution. [[lines 31-37](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-review-pull-requests.md?plain=1#L31-L37)] [[Source](https://code.claude.com/docs/en/code-review-pull-requests#respond-to-findings)]
* Findings are shown in the Checks tab, and the check run concludes as neutral or skipped (both count as passing). Re-run forces a new review after a push that kept the earlier result. [[lines 41-64](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-review-pull-requests.md?plain=1#L41-L64)] [[Source](https://code.claude.com/docs/en/code-review-pull-requests#check-run-output)]
* Scripting guidance: handle the `Code review not repeated` title, and treat a missing severity line as no verdict. [[lines 105-108](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-review-pull-requests.md?plain=1#L105-L108)] [[Source](https://code.claude.com/docs/en/code-review-pull-requests#read-the-result-from-a-script)]
* Comment command details: how to confirm a review was queued, how drafts and forks behave, and what happens when the GitHub Action also uses the `@claude` trigger. [[lines 116-169](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/code-review-pull-requests.md?plain=1#L116-L169)] [[Source](https://code.claude.com/docs/en/code-review-pull-requests#request-a-review)]

#### [desktop](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* Side chats now work in local, SSH, WSL, and cloud sessions. [[line 523](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/desktop.md?plain=1#L523)] [[Source](https://code.claude.com/docs/en/desktop#ask-a-side-question-without-derailing-the-session)]
* The session menu now offers **Continue in cloud**, which carries the conversation over as a summary, and **Open in** an editor or file manager. [[lines 575-578](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/desktop.md?plain=1#L575-L578)] [[Source](https://code.claude.com/docs/en/desktop#continue-in-another-surface)]
* New "SSH session stops or fails to start" troubleshooting section with a table of error card titles, their causes, and fixes. [[lines 2538-2554](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/desktop.md?plain=1#L2538-L2554)] [[Source](https://code.claude.com/docs/en/desktop#ssh-session-stops-or-fails-to-start)]

#### [desktop-scheduled-tasks](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/desktop-scheduled-tasks.md) [[Source](https://code.claude.com/docs/en/desktop-scheduled-tasks)]

* If a task's model requires usage credits on your plan, Desktop can skip its runs, including Run now. Switch the model or choose to continue with usage credits. [[line 145](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/desktop-scheduled-tasks.md?plain=1#L145)] [[Source](https://code.claude.com/docs/en/desktop-scheduled-tasks#how-scheduled-tasks-run)]
* The task detail page has a Status toggle (Active or Paused). [[line 177](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/desktop-scheduled-tasks.md?plain=1#L177)] [[Source](https://code.claude.com/docs/en/desktop-scheduled-tasks#manage-scheduled-tasks)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* Added error lookup rows for "Claude stopped here because <model> now requires usage credits", the mods message "changed a slash command's typed line", and the Desktop SSH error cards. [[lines 49-518](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/errors.md?plain=1#L49)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]
* Expanded the section on an unanswered Fable usage-credits prompt. It now covers the new message, how to recover in a terminal, a background session, or Remote Control, and the behavior before v2.1.236. [[lines 1040-1059](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/errors.md?plain=1#L1040-L1059)] [[Source](https://code.claude.com/docs/en/errors#the-prompt-to-confirm-went-unanswered)]

#### [hooks-guide](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/hooks-guide.md) [[Source](https://code.claude.com/docs/en/hooks-guide)]

* Added context on when to use HTTP hooks, and a clearer example that sends `PostToolUse` events to an audit service. [[lines 902-914](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/hooks-guide.md?plain=1#L902-L914)] [[Source](https://code.claude.com/docs/en/hooks-guide#http-hooks)]

#### [model-config](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/model-config.md) [[Source](https://code.claude.com/docs/en/model-config)]

* Reworked the Fable usage-credits prompt. It waits until you answer, but it can close at the `dialogExpiry` deadline (five minutes by default) in some sessions. After the deadline, the turn ends and your model is kept. Documented how Remote Control, split-pane teammates, background sessions, and Agent SDK apps behave. [[lines 101-110](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/model-config.md?plain=1#L101-L110)] [[Source](https://code.claude.com/docs/en/model-config#fable-and-usage-credits)]
* `/model` in non-interactive mode (`-p`) applies to the current session only, and requires v2.1.205 or later. [[line 139](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/model-config.md?plain=1#L139)] [[Source](https://code.claude.com/docs/en/model-config#setting-your-model)]
* Clarified how excluded models are hidden from the picker on third-party providers, and how blocked selections are handled. [[lines 280-300](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/model-config.md?plain=1#L280-L300)] [[Source](https://code.claude.com/docs/en/model-config#restrict-model-selection)]
* Cybersecurity fallback setup on third-party providers now lists per-model requirements (`ANTHROPIC_DEFAULT_FABLE_MODEL`, `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL`). [[lines 628-634](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/model-config.md?plain=1#L628-L634)] [[Source](https://code.claude.com/docs/en/model-config#enable-fallback-on-bedrock-agent-platform-and-foundry)]

#### [plugins/mods/api](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/api.md) [[Source](https://code.claude.com/docs/en/plugins/mods/api)]

* Added `$.store` to the mods API table. It is a JSON key-value store kept between local sessions on the same machine. [[line 417](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/api.md?plain=1#L417)] [[Source](https://code.claude.com/docs/en/plugins/mods/api#reach-files-processes-and-the-network)]

#### [plugins/mods/events](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/events.md) [[Source](https://code.claude.com/docs/en/plugins/mods/events)]

* New "Stop a prompt" section: return `{ drop: 'the reason' }` from `prompt.submit`. It lists cases where the prompt still goes through (late drop, failed hook, forked skill). [[lines 285-297](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/events.md?plain=1#L285-L297)] [[Source](https://code.claude.com/docs/en/plugins/mods/events#stop-a-prompt)]
* New "Change command arguments" section: rewrite a command's args from a `command.run` hook. A `prompt.submit` rewrite of `text` should skip commands when `e.command` is set, which requires v2.1.299 or later. [[lines 299-303](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/events.md?plain=1#L299-L303)] [[Source](https://code.claude.com/docs/en/plugins/mods/events#change-command-arguments)]

#### [plugins/mods/interface](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/interface.md) [[Source](https://code.claude.com/docs/en/plugins/mods/interface)]

* `session.start` can read the saved count from `$.store`. [[line 158](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/interface.md?plain=1#L158)] [[Source](https://code.claude.com/docs/en/plugins/mods/interface#build-a-pane-with-tabs)]
* Backdrop guidance: check `Svg` markup against the limits if a backdrop is blank in Desktop. The pointer-light example gained verification steps. [[lines 440-545](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/interface.md?plain=1#L440-L545)] [[Source](https://code.claude.com/docs/en/plugins/mods/interface#put-a-backdrop-behind-the-conversation)]
* The notes example doesn't reload saved notes. Read them in `session.start`, as `hello-tabs` does. [[line 1167](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/interface.md?plain=1#L1167)] [[Source](https://code.claude.com/docs/en/plugins/mods/interface#take-typed-input-and-draw-a-row-for-each-item)]
* "Keep state" now documents `$.store`: lifetime, JSON file location, `get`/`set`, missing values in cloud sessions (use defaults), and the non-atomic get/set race between local sessions. [[lines 1249-1366](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/interface.md?plain=1#L1249-L1366)] [[Source](https://code.claude.com/docs/en/plugins/mods/interface#keep-state)]

#### [plugins/mods/reference](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/reference.md) [[Source](https://code.claude.com/docs/en/plugins/mods/reference)]

* New limits for backdrop `Svg` sources in the Desktop app: 128 nesting levels, 512 `fe*` filter elements, 256 pattern/mask/clipPath/marker elements, and a depth-times-links cap of 4,096. [[lines 445-447](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/plugins/mods/reference.md?plain=1#L445-L447)] [[Source](https://code.claude.com/docs/en/plugins/mods/reference#limits)]

#### [routines](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/routines.md) [[Source](https://code.claude.com/docs/en/routines)]

* Note on the dialog variant that shows Repositories and Environment up front. If you skip the repository and add only a schedule trigger, you create a claude.ai chat task instead of a Claude Code task. [[lines 72-103](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/routines.md?plain=1#L72-L103)] [[Source](https://code.claude.com/docs/en/routines#create-from-the-web)]
* New troubleshooting entry: a scheduled task can be turned off with a usage-credits notice when its model needs credits. [[line 513](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/routines.md?plain=1#L513)] [[Source](https://code.claude.com/docs/en/routines#a-scheduled-task-turned-off-with-a-usage-credits-notice)]

#### [worktrees](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/worktrees.md) [[Source](https://code.claude.com/docs/en/worktrees)]

* Documented what Claude checks when you exit a session in a worktree it created. Gitignored files such as `.env` don't count, so copy them out first. [[line 67](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/worktrees.md?plain=1#L67)] [[Source](https://code.claude.com/docs/en/worktrees#clean-up-worktrees)]
* Resuming a session that ended isolated in its worktree returns it to that worktree and keeps it isolated. [[line 85](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/worktrees.md?plain=1#L85)] [[Source](https://code.claude.com/docs/en/worktrees#resume-without-worktree)]
* Subagent worktree cleanup: worktrees with changes or new commits stay until the periodic sweep, and clean ones can be removed right away. WorktreeCreate hook worktrees are handled by WorktreeRemove. [[lines 140-157](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/worktrees.md?plain=1#L140-L157)] [[Source](https://code.claude.com/docs/en/worktrees#isolate-subagents-with-worktrees)]
* New worktrees branch from the default branch. Set `worktree.baseRef` to branch from your current work instead. Git config errors that block creation are now matched to fixes. [[lines 175-365](https://github.com/gpambrozio/ClaudeDocs/blob/3094daa1cf8f174ecc3956ac37112d9abb1fcbad/docs-md/claude-code/worktrees.md?plain=1#L175)] [[Source](https://code.claude.com/docs/en/worktrees#choose-the-base-branch)]

-----

## API changes

No API documentation changes today.
