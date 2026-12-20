# [Claude docs changes for December 20th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/58f544caabb635db86bd2a466d0fbb8ad801234f) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/58f544caabb635db86bd2a466d0fbb8ad801234f)]

## Executive Summary
- From February 16, 2027, plan mode in cloud-provider, gateway, feature-flag-disabled, and VS Code-telemetry-off sessions can show permission prompts instead of the auto mode classifier's review (Claude Code v2.1.348+).
- New Claude Academy enrollments endpoint (`GET /v1/organizations/academy/enrollments`) for Claude Enterprise organizations, and the Delete Admin API Key endpoint was removed from the docs.
- Delete responses for vaults, vault credentials, user profiles and session resources now return a typed ID field (`vault_id`, `vault_credential_id`, `session_resource_id`), and the old `id` field is deprecated.
- New `cmek_not_approved` error (HTTP 400) is documented for the Messages API, and the compliance API gained new activity types and Code Review spend limit fields.
- `skipAutoPermissionPrompt` does nothing in Claude Code v2.1.353 and later, and the Claude Security sandbox docs now list which sign-in methods work.

## New Claude Code versions

No new Claude Code versions today.

-----

## Claude Code changes

### Changed documents

#### [auto-mode-classifier-billing](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/auto-mode-classifier-billing.md) [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing)]

* From February 16, 2027, `CLAUDE_CODE_AUTO_MODE_SERVER=0` stops Claude Code's own classifier requests on any provider. [[line 70](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/auto-mode-classifier-billing.md?plain=1#L70)] [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing#when-claude-codes-own-classifier-requests-end)]
* Sessions in a region without the checks yet are added to the list of sessions that get approval prompts. [[line 88](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/auto-mode-classifier-billing.md?plain=1#L88)] [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing#sessions-without-the-servers-checks)]

#### [claude-security](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/claude-security.md) [[Source](https://code.claude.com/docs/en/claude-security)]

* The sandbox now lists which sign-ins work: Claude Code login, active `gcloud` account, or provider keys and tokens in environment variables. Other cloud sign-ins (AWS profile, AWS SSO, `az login`, ADC) should scan in a session on Linux. [[lines 301-306](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/claude-security.md?plain=1#L301-L306)] [[Source](https://code.claude.com/docs/en/claude-security#scan-from-your-shell)]
* The GitHub Actions requirements are now a list. The docs show how to pin plugin version 0.13.1. [[lines 343-354](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/claude-security.md?plain=1#L343-L354)] [[Source](https://code.claude.com/docs/en/claude-security#scan-pull-requests-in-github-actions)]

#### [code-review-customize](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/code-review-customize.md) [[Source](https://code.claude.com/docs/en/code-review-customize)]

* Clarified which rulesets count as branch protection: "Restrict updates", or "Require a pull request before merging" with at least one approval. Non-default branches also need approvals dismissed on a new push, or approval of the last push. [[line 235](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/code-review-customize.md?plain=1#L235)] [[Source](https://code.claude.com/docs/en/code-review-customize#what-counts-as-branch-protection)]

#### [desktop-ssh](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/desktop-ssh.md) [[Source](https://code.claude.com/docs/en/desktop-ssh)]

* Tasks on a Windows remote with Microsoft's OpenSSH Server 9.5 keep running after the connection closes. [[line 177](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/desktop-ssh.md?plain=1#L177)] [[Source](https://code.claude.com/docs/en/desktop-ssh#leave-a-task-running)]

#### [desktop-ssh-admin](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/desktop-ssh-admin.md) [[Source](https://code.claude.com/docs/en/desktop-ssh-admin)]

* The same OpenSSH Server 9.5 detail was added to the table on tasks running while Desktop is disconnected. [[line 285](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/desktop-ssh-admin.md?plain=1#L285)] [[Source](https://code.claude.com/docs/en/desktop-ssh-admin#windows-remote-machines)]

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* Removed many "as of vX" and "requires vX" version notes, such as on the Foundry auth token, the byte stream idle timeout, and OTEL metrics variables. [[line 147](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/env-vars.md?plain=1#L147)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]

#### [google-vertex-ai](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/google-vertex-ai.md) [[Source](https://code.claude.com/docs/en/google-vertex-ai)]

* Reworded the callout for users of Claude Models on Google Cloud (Anthropic managed) or Agent Platform in Desktop's Code tab, who need different setup steps. [[lines 28-34](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/google-vertex-ai.md?plain=1#L28-L34)] [[Source](https://code.claude.com/docs/en/google-vertex-ai#claude-code-on-google-clouds-agent-platform)]

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* New section "Permission prompts in plan mode from February 16, 2027". In Claude Code v2.1.348+, prompts can replace the auto mode classifier's review in cloud provider or gateway sessions, sessions with feature-flag fetching disabled, and VS Code sessions with telemetry off. [[lines 331-347](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/permission-modes.md?plain=1#L331-L347)] [[Source](https://code.claude.com/docs/en/permission-modes#permission-prompts-in-plan-mode-from-february-16-2027)]
* The section lists exceptions: plan mode entered from auto mode, `-p`/SDK runs with nobody to answer, and scheduled tasks. Read-only commands and allow-rule matches run without a prompt. [[lines 340-347](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/permission-modes.md?plain=1#L340-L347)] [[Source](https://code.claude.com/docs/en/permission-modes#permission-prompts-in-plan-mode-from-february-16-2027)]
* The plan mode table and the descriptions of classifier review during planning were reworded to match. [[line 31](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/permission-modes.md?plain=1#L31)] [[Source](https://code.claude.com/docs/en/permission-modes#available-modes)]

#### [pr-steward-setup](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/pr-steward-setup.md) [[Source](https://code.claude.com/docs/en/pr-steward-setup)]

* From February 16, 2027, self-hosted runners need Claude Code v2.1.345 or later to run PR Steward. The docs link to the runner update steps and advise removing `CLAUDE_CODE_AUTO_MODE_SERVER=0`. [[lines 285-294](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/pr-steward-setup.md?plain=1#L285-L294)] [[Source](https://code.claude.com/docs/en/pr-steward-setup#run-pr-steward-in-a-self-hosted-environment)]

#### [settings-reference](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* `skipAutoPermissionPrompt` does nothing in v2.1.353 and later. The key is still accepted, and on v2.1.352 or earlier it skips the one-time auto mode notice. [[line 1284](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/settings-reference.md?plain=1#L1284)] [[Source](https://code.claude.com/docs/en/settings-reference#skipautopermissionprompt)]
* `useAutoModeDuringPlan` now says the classifier "can" review shell commands during planning. [[line 967](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/settings-reference.md?plain=1#L967)] [[Source](https://code.claude.com/docs/en/settings-reference#useautomodeduringplan)]

#### [agent-sdk/permissions](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/agent-sdk/permissions.md) [[Source](https://code.claude.com/docs/en/agent-sdk/permissions)]

* Plan mode calls "can" rather than always go to auto mode's classifier instead of your callback. [[line 55](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/claude-code/agent-sdk/permissions.md?plain=1#L55)] [[Source](https://code.claude.com/docs/en/agent-sdk/permissions#how-permissions-are-evaluated)]

-----

## API changes

### New Documents

#### [organization/academy](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/organization/academy.md) [[Source](https://platform.claude.com/docs/en/api/organization/academy)]

New Claude Academy resource in the Admin API. It has an Academy Enrollments list endpoint (`GET /v1/organizations/academy/enrollments`) that shows members' progress in Claude Academy courses. It needs an Admin API key with the `read:academy` scope and is available to Claude Enterprise organizations only. It is not available to Console organizations or to HIPAA-ready organizations. Matching pages exist under `api/beta/organization/academy` and `academy/enrollments`, plus `enrollments/list` pages.

#### [organization/academy/enrollments](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/organization/academy/enrollments.md) [[Source](https://platform.claude.com/docs/en/api/organization/academy/enrollments)]

Reference for the enrollment object and the list parameters (`limit`, `order`, `order_by`, and others). The list covers only current members' enrollments that count toward the organization.

#### [organization/academy/enrollments/list](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/organization/academy/enrollments/list.md) [[Source](https://platform.claude.com/docs/en/api/organization/academy/enrollments/list)]

Reference page for List Academy Enrollments.

### Changed documents

#### [beta/messages/create](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/beta/messages/create.md) [[Source](https://platform.claude.com/docs/en/api/beta/messages/create)]

* New `cmek_not_approved` error (HTTP 400). It means Anthropic has not approved, or has paused or withdrawn, customer-managed encryption keys for the organization, project or user profile. [[lines 8634-8637](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/beta/messages/create.md?plain=1#L8634-L8637)] [[Source](https://platform.claude.com/docs/en/api/beta/messages/create#errors)]
* The refusal category description now says a request may involve work that could speed up frontier AI development, replacing the "competing AI models" wording. [[line 7517](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/beta/messages/create.md?plain=1#L7517)] [[Source](https://platform.claude.com/docs/en/api/beta/messages/create#returns)]

#### [beta/sessions/resources](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/beta/sessions/resources.md) [[Source](https://platform.claude.com/docs/en/api/beta/sessions/resources)]

* The Delete Session Resource response adds `session_resource_id`. `id` is deprecated and always has the same value. [[lines 1233-1240](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/beta/sessions/resources.md?plain=1#L1233-L1240)] [[Source](https://platform.claude.com/docs/en/api/beta/sessions/resources#returns)]

#### [beta/vaults](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/beta/vaults.md) [[Source](https://platform.claude.com/docs/en/api/beta/vaults)]

* Delete vault and delete credential responses add `vault_id` and `vault_credential_id`. `id` is deprecated. [[lines 1031-1038](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/beta/vaults.md?plain=1#L1031-L1038)] [[Source](https://platform.claude.com/docs/en/api/beta/vaults#returns)]
* The same typed ID change applies to the user profile delete response (`beta/user_profiles`).

#### [compliance/activities/list](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/compliance/activities/list.md) [[Source](https://platform.claude.com/docs/en/api/compliance/activities/list)]

* New activity type `claude_code_runner_pool_proxy_key_minted`, for an agent proxy key minted for a self-hosted runner pool. Credential revocation now also covers the `agent_proxy_key` credential type. [[line 483](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/compliance/activities/list.md?plain=1#L483)] [[Source](https://platform.claude.com/docs/en/api/compliance/activities/list#query-parameters)]
* Code Review config activities now carry monthly spend limit fields in US cents: `repo_monthly_limit_usd_cents` and `previous_repo_monthly_limit_usd_cents` for the default, and `monthly_limit_usd_cents` and `previous_monthly_limit_usd_cents` per repository. [[lines 32399-32420](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/compliance/activities/list.md?plain=1#L32399-L32420)] [[Source](https://platform.claude.com/docs/en/api/compliance/activities/list#returns)]

#### [compliance/organizations/settings](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/compliance/organizations/settings.md) [[Source](https://platform.claude.com/docs/en/api/compliance/organizations/settings)]

* Two new organization settings, `connector_file_downloads_enabled` and `connector_file_uploads_enabled`.

#### [organization](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/organization.md) [[Source](https://platform.claude.com/docs/en/api/organization)]

* Removed the Delete Admin API Key endpoint (`DELETE /v1/organizations/api_keys/{api_key_id}`) from the organization reference, from `organization/api_keys`, and from the beta equivalents.
* Added the Academy resource and the enrollments endpoint.

#### [$shared](https://github.com/gpambrozio/ClaudeDocs/blob/58f544caabb635db86bd2a466d0fbb8ad801234f/docs-md/api/api/$shared.md) [[Source](https://platform.claude.com/docs/en/api/$shared)]

* `CMEKNotApprovedErrorDetails` and the `cmek_not_approved` error moved from the beta-only types into the shared, non-beta error types.

#### SDK reference pages (Go, Java, C#, PHP, Python, Ruby, TypeScript)

* The per-language SDK reference pages (the beta, messages, sessions, vaults and user profiles pages) were regenerated with the same changes: the `cmek_not_approved` error, typed IDs in delete responses, Academy and the removed Admin API key deletion.
