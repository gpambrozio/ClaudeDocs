# [Claude docs changes for December 25th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/7e4e673bf777c8b6af703a987fa24ecae225a2a8) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/7e4e673bf777c8b6af703a987fa24ecae225a2a8)]

## Executive Summary
- Claude Projects docs add a "Let Claude read another project" feature, with a per-project **Let Claude access this project from elsewhere** setting and Claude Duet integration.
- The Compliance API organization settings reference now describes every setting key, including its admin-UI label and what it controls.
- Compliance API Artifact listing is broadened from "Claude Code Artifacts" to all Artifacts (Claude Code, chat, Cowork, and built-in Artifact types).
- Remote Control Trusted Devices docs clarify the sign-in refresh flow, passkey requirements, and the new enrollment email.

## New Claude Code versions

No new versions today.

-----

## Claude Code changes

### Changed documents

#### [claude-projects](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/claude-projects.md) [[Source](https://code.claude.com/docs/en/claude-projects)]

* Clarified that turning off project messaging clears the **Always allow** choices for messages only. [[line 367](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/claude-projects.md?plain=1#L367)] [[Source](https://code.claude.com/docs/en/claude-projects#stop-messages-between-projects)]
* New section "Let Claude read another project". Claude in your other projects can read a project's conversation, threads, files, instructions and sometimes memory, and can stop, rename, archive or restore its threads. It is available on Pro, Max and Ultra and is off by default. Claude asks for access, and **Always allow** turns the setting on. [[lines 369-373](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/claude-projects.md?plain=1#L369-L373)] [[Source](https://code.claude.com/docs/en/claude-projects#let-claude-read-another-project)]
* How to turn access on or off in **Project settings > General**, and how Claude Duet's "Access all my projects" interacts with it. [[lines 375-379](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/claude-projects.md?plain=1#L375-L379)] [[Source](https://code.claude.com/docs/en/claude-projects#turn-claudes-access-to-a-project-on-or-off)]
* Added the **Let Claude access this project from elsewhere** row to the project settings table. [[line 497](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/claude-projects.md?plain=1#L497)] [[Source](https://code.claude.com/docs/en/claude-projects#project-settings-reference)]

#### [remote-control](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/remote-control.md) [[Source](https://code.claude.com/docs/en/remote-control)]

* Trusted Devices: members can refresh their sign-in by signing in again or by confirming with biometrics or a passkey. In a browser or the desktop app, the passkey must be set up on their account and work on that device. [[line 305](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/remote-control.md?plain=1#L305)] [[Source](https://code.claude.com/docs/en/remote-control#trusted-devices)]
* Rollout behavior rewritten. First use enrolls the device through a sign-in. Members without a working passkey or biometrics sign in again. Desktop and mobile apps can enroll at sign-in, and browsers can enroll when a session is opened shortly after sign-in. [[lines 324-328](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/remote-control.md?plain=1#L324-L328)] [[Source](https://code.claude.com/docs/en/remote-control#what-members-see)]
* New enrollment email, "Security alert: new trusted device added to your Claude account". Members who didn't sign in should revoke the device. [[line 328](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/claude-code/remote-control.md?plain=1#L328)] [[Source](https://code.claude.com/docs/en/remote-control#what-members-see)]

-----

## API changes

### Changed documents

#### [compliance](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance.md) [[Source](https://platform.claude.com/docs/en/api/compliance)]

* Organization settings reference: every boolean setting key (access transparency, artifacts, Claude Code, Claude Science, and others) now has a description, usually with its admin-UI label. This replaces the single `claude_science_enabled` note with a note that labels can change and differ between organizations. [[lines 186550-187190](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance.md?plain=1#L186550-L187190)] [[Source](https://platform.claude.com/docs/en/api/compliance#returns)]
* Artifacts listing now covers all Artifacts, not only Claude Code ones. Permanently deleted or retention-removed Artifacts are excluded. Artifacts attached to chat messages are a separate resource, downloaded via `GET /v1/compliance/apps/artifacts/{artifact_version_id}/content`. The `code` artifact type now means a page or site not made from an Artifact type, from any Claude product. [[line 191748](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance.md?plain=1#L191748)] [[Source](https://platform.claude.com/docs/en/api/compliance#returns)]

#### [compliance/apps](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance/apps.md) [[Source](https://platform.claude.com/docs/en/api/compliance/apps)]

* Same Artifact listing scope and `artifact_type` clarifications as above.

#### [compliance/apps/code](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance/apps/code.md) [[Source](https://platform.claude.com/docs/en/api/compliance/apps/code)]

* Same Artifact listing scope and `artifact_type` clarifications as above.

#### [compliance/apps/code/artifacts](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance/apps/code/artifacts.md) [[Source](https://platform.claude.com/docs/en/api/compliance/apps/code/artifacts)]

* Same Artifact listing scope and `artifact_type` clarifications. The Artifact description now says it can be a page or site from Claude Code, chat or Cowork.

#### [compliance/apps/code/artifacts/list](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance/apps/code/artifacts/list.md) [[Source](https://platform.claude.com/docs/en/api/compliance/apps/code/artifacts/list)]

* Same Artifact listing scope and `artifact_type` clarifications as above.

#### [compliance/organizations](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance/organizations.md) [[Source](https://platform.claude.com/docs/en/api/compliance/organizations)]

* Per-setting descriptions added to the organization settings schema, as in the main compliance reference.

#### [compliance/organizations/settings](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance/organizations/settings.md) [[Source](https://platform.claude.com/docs/en/api/compliance/organizations/settings)]

* Per-setting descriptions added to the settings schema, as in the main compliance reference.

#### [compliance/organizations/settings/retrieve](https://github.com/gpambrozio/ClaudeDocs/blob/7e4e673bf777c8b6af703a987fa24ecae225a2a8/docs-md/api/api/compliance/organizations/settings/retrieve.md) [[Source](https://platform.claude.com/docs/en/api/compliance/organizations/settings/retrieve)]

* Per-setting descriptions added to the retrieve response schema, as in the main compliance reference.
