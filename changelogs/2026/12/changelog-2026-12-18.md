# [Claude docs changes for December 18th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/4714d8a21b25d339fd74eb117adc246ec9ea7440) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/4714d8a21b25d339fd74eb117adc246ec9ea7440)]

## Executive Summary
- Claude Code 2.1.352 adds `/code-review --stack`, per-parameter MCP deny/ask rules, a `pluginRedirects` managed setting, `/diff` tabs for multiple repositories, and fast mode on Claude Models on Google Cloud (Anthropic managed). It also fixes a long list of session, resume, auth and subagent bugs.
- Companies can now offer Enterprise Frontier Safeguards (EFS, beta) to their own customers. A new 17-page "platforms" guide set covers onboarding, offboarding, eligibility rules, buckets, Bedrock and Google Cloud setup, and troubleshooting. A promptable vs. non-promptable offerings guide and a ZDR end-customer application flow were added to User Profiles.
- Claude apps gateway docs were reorganized and expanded: JSONPath group mapping (`groups_jsonpath`), IdP access through a proxy, proxy-only egress, fail-closed spend enforcement, pooled budgets, and logging spend by group.
- Claude Ship now supports a delegated "Claude Ship Admin" permission, and the Desktop app can move a claude.ai chat into Claude Code.
- Rust SDK examples were updated across the API docs to use builders and `Client::from_env()`. Deprecated beta header values were removed from the API reference.

## New Claude Code versions

### [2.1.352](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/versions/2.1.352.md)

#### New features

* `/code-review --stack` reviews a branch and the branches it is stacked on in one run. Findings are grouped by branch, and with `--comment` each finding goes to its own branch's pull request
* Deny and ask rules can target one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`
* `pluginRedirects` managed setting lets organizations move users from a plugin to a vetted copy in their own marketplace
* `/diff` has tabs for the session's repositories (such as ones added with `/add-dir`) and works in a folder holding several repositories
* `sandbox.network.allowLocalPorts` lets sandboxed commands on macOS reach specific localhost ports
* Fast mode (`/fast`) on Claude Models on Google Cloud (Anthropic managed) for Opus 5.5 and the newest Fable, with fallback to standard speed if refused
* `OTEL_LOG_TOOL_NAMES` logs MCP, skill and plugin names (not inputs) in OpenTelemetry events
* The `/claude-api` skill supports Rust and uses the Anthropic SDK for Rust in Rust projects
* Startup warning when `CLAUDE_CONFIG_DIR` starts with `~`, and new `/doctor` warnings for macOS file-watching memory use and slow shell startup
* Claude Tag: `!effort <level>` in Slack sets effort per thread, and access bundles accept path patterns in allowed domains
* VS Code: warning in the last 3 days before sign-in expires
* Claude Code on the web: warning for repositories you may not be able to push to, and a "Skip for now" button in the GitHub setup step

#### Existing feature improvements

* `/model` behind a Claude apps gateway shows the Opus, Sonnet and Haiku versions the gateway offers, and gateway sessions now default to the newest Opus and Sonnet (set `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` to stay on older ones)
* `/mcp` lists `.mcp.json` servers that are pending approval or rejected, with what to do about each
* Auto mode's subagent safety check on Bedrock, Vertex, Foundry and gateways now reads your recent messages
* Node `fetch`/`https` in the sandbox: Claude is told to retry with `NODE_USE_ENV_PROXY=1`, which sandbox auto-allow now accepts
* Windows Grep and Glob are faster by reusing one search process
* `/code-review` in `claude -p` and VS Code on Opus 5.5 and Fable below max effort looks for missed bugs and hides minor findings (`--include-nits`, `--include-pre-existing` show them)
* Auto mode blocks a recursive delete flagged by its safety check even if an ask rule covers it
* The Artifact tool publishes files up to 32 MiB (was 23 MiB)
* Pro, Max and Ultra sessions with custom TLS settings use paths under `/v1/messages/` (proxy rules should match the prefix; all paid subscriptions from January 5, 2027)
* Experimental `CLAUDE_CODE_ENABLE_XAA` MCP sign-in removed in favor of normal OAuth
* Self-hosted runner: breaking changes to log text and `EnterWorktree` (refuses submodules or repositories the session didn't start with)

#### Major bug fixes

* Fixed headless/SDK/cloud sessions losing earlier conversation on resume, and `claude -p` results holding only the last part of an answer
* Fixed a message lost when sent after `/clear`, and Esc after a started command or edit wrongly telling Claude it was rejected
* Fixed workflow agents restarting from scratch after a usage-limit reset or resume
* Fixed worktree removal deleting files of a disk mounted inside it, and `claude purge` deleting sessions of similarly named projects
* Fixed "Prompt is too long" failures on Bedrock/Vertex/Foundry/gateways caused by one very long message, and multi-gigabyte transcript growth from compaction
* Fixed Claude Desktop overwriting the signed-in account in `~/.claude.json`, unexpected sign-outs, and several claude.ai connector, skill and plugin sync problems
* Fixed gateway model fallback: turns move to the previous model when a gateway refuses the newest, and `claude --agent` steps down when its model is unavailable
* Fixed tool calls failing with missing parameters behind gateways that send input all at once, and `CLAUDE_CODE_EXTRA_BODY` thinking settings breaking prompts
* Fixed multiple background subagent, teammate and plan-mode issues, plus `/goal` turn limits
* Fixed git commands prompting every time below a home folder that is a git repository

-----

## Claude Code changes

### Changed documents

#### [Approvals GitHub rules](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/approvals-github-rules.md) [[Source](https://code.claude.com/docs/en/approvals-github-rules)]

* A Claude Ship admin can turn off the organization policy or turn off Approvals. [[line 106](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/approvals-github-rules.md?plain=1#L106)] [[Source](https://code.claude.com/docs/en/approvals-github-rules#who-can-change-or-loosen-a-policy)]

#### [Authentication](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/authentication.md) [[Source](https://code.claude.com/docs/en/authentication)]

* The cloud provider team setup steps were condensed into a pointer to each provider's page.
* Gateway-only sign-in conditions are now listed: terminal or IDE start, `forceLoginMethod: "gateway"` or `forceLoginGatewayUrl`, and no cloud-provider variable.

#### [Claude apps gateway](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/claude-apps-gateway.md) [[Source](https://code.claude.com/docs/en/claude-apps-gateway)]

* Reorganized, with a link to availability and limitations and a CI pipelines section. Related pages (`gateways`, `llm-gateway-protocol`, deploy, AWS and GCP guides) were similarly tightened and reworked.

#### [Claude apps gateway config](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/claude-apps-gateway-config.md) [[Source](https://code.claude.com/docs/en/claude-apps-gateway-config)]

* New `oidc.groups_jsonpath` option reads groups from a list of objects using RFC 9535 JSONPath. Requires v2.1.331+. [[line 106](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/claude-apps-gateway-config.md?plain=1#L106)] [[Source](https://code.claude.com/docs/en/claude-apps-gateway-config#read-groups-from-a-list-of-objects)]
* New steps for routing IdP requests through a forward proxy (`oidc.use_proxy`), and connecting to the IdP by hostname with `CLAUDE_GATEWAY_IDP_CONNECT_BY_HOSTNAME=1`.
* New "proxy-only egress" mode via `CLAUDE_GATEWAY_PROXY_IS_EGRESS_BOUNDARY=1`, with security warnings and the conditions required to enable it.
* Store options `max_connections`, `connect_timeout_seconds` and `readiness_grace_seconds` documented; upstream failover and key-rotation notes clarified.

#### [Claude apps gateway spend limits](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/claude-apps-gateway-spend-limits.md) [[Source](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits)]

* Pooled group budgets, `admin.group_limit_mode: max`, and a clear cap-resolution order.
* New `enforcement.fail_closed_on_error` option to return `429 billing_error` when the spend store is unreachable.
* New "Log spend by group" section using `admin.billing_group_tag` (requires v2.1.327+), plus documented pagination cursors for the admin endpoints.

#### [Claude Models on Google Cloud (Anthropic managed)](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/claude-models-on-google-cloud-anthropic-managed.md) [[Source](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed)]

* Minor update.

#### [Claude Ship](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/claude-ship.md) [[Source](https://code.claude.com/docs/en/claude-ship)]

* New "Delegate Claude Ship administration" section: on Enterprise, Owners can grant a Claude Ship Admin permission through custom roles and groups. Admins manage Code Review, PR Steward and Approvals but can't add credits or change spend limits. [[lines 77-98](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/claude-ship.md?plain=1#L77-L98)] [[Source](https://code.claude.com/docs/en/claude-ship#delegate-claude-ship-administration)]

#### [Costs](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/costs.md) [[Source](https://code.claude.com/docs/en/costs)]

* The contract-pricing steps for the `modelPricing` setting were restructured into write, deploy and confirm steps, with `overrides` and `multiplier` described. [[lines 175-192](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/costs.md?plain=1#L175-L192)] [[Source](https://code.claude.com/docs/en/costs#report-spend-at-your-contracted-rates)]

#### [Data usage](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/data-usage.md) [[Source](https://code.claude.com/docs/en/data-usage)]

* You can ask Anthropic to delete its copies of local sessions run with your claude.ai account (Settings > "Delete sessions stored by Anthropic"). [[line 70](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/data-usage.md?plain=1#L70)] [[Source](https://code.claude.com/docs/en/data-usage#data-retention)]

#### [Desktop](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/desktop.md) [[Source](https://code.claude.com/docs/en/desktop)]

* New "Move a chat to Claude Code" section: move a claude.ai chat to a local session or add it with `@` (gradual rollout). [[lines 674-682](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/desktop.md?plain=1#L674-L682)] [[Source](https://code.claude.com/docs/en/desktop#move-a-chat-to-claude-code)]

#### [Desktop iOS simulator](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/desktop-ios-simulator.md) [[Source](https://code.claude.com/docs/en/desktop-ios-simulator)]

* New section on testing with strict sandbox mode on, and how to turn it off to let Claude build and run your app. [[lines 168-178](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/desktop-ios-simulator.md?plain=1#L168-L178)] [[Source](https://code.claude.com/docs/en/desktop-ios-simulator#test-your-app-with-strict-sandbox-mode-on)]

#### [Desktop SSH](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/desktop-ssh.md) [[Source](https://code.claude.com/docs/en/desktop-ssh)]

* Restructured: the SSH host field options, worktree folder steps and host-key checks were simplified.
* New "Reduce permission prompts and questions" section covering Auto mode, allow rules and `permissions.denyInsteadOfPrompting` (v2.1.319+).

#### [Fast mode](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/fast-mode.md) [[Source](https://code.claude.com/docs/en/fast-mode)]

* New section "Use fast mode on Claude Models on Google Cloud (Anthropic managed)": Opus 5.5 and Fable 5.2, requires v2.1.352+, enabled via `/fast` or `--settings '{"fastMode": true}'`, with fallback messages. `fastMode` in saved settings is ignored on this provider. [[lines 204-220](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/fast-mode.md?plain=1#L204-L220)] [[Source](https://code.claude.com/docs/en/fast-mode#use-fast-mode-on-claude-models-on-google-cloud-anthropic-managed)]

#### [Gateways](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/gateways.md) [[Source](https://code.claude.com/docs/en/gateways)]

* Condensed overview of how a gateway works and the two kinds of credentials.

#### [Google Vertex AI](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/google-vertex-ai.md) [[Source](https://code.claude.com/docs/en/google-vertex-ai)]

* Example `ANTHROPIC_VERTEX_BASE_URL` now ends in `/v1`, and some notes were trimmed.

#### [Managed settings](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/managed-settings.md) [[Source](https://code.claude.com/docs/en/managed-settings)]

* New limit: using a Console API key from a repository's settings can lose server-managed settings. [[line 317](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/managed-settings.md?plain=1#L317)] [[Source](https://code.claude.com/docs/en/managed-settings#what-a-developer-can-change)]

#### [MCP](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/mcp.md) [[Source](https://code.claude.com/docs/en/mcp)]

* Updated for skills from connectors (organization opt-in) and the removal of the experimental XAA sign-in.

#### [Self-hosted environments deploy](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/self-hosted-environments-deploy.md) [[Source](https://code.claude.com/docs/en/self-hosted-environments-deploy)]

* Updated deployment guidance.

#### [Server-managed settings](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/server-managed-settings.md) [[Source](https://code.claude.com/docs/en/server-managed-settings)]

* Added a security consideration about repository API keys.

#### [Settings reference](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/claude-code/settings-reference.md) [[Source](https://code.claude.com/docs/en/settings-reference)]

* Updated for new settings in 2.1.352 (`pluginRedirects`, `sandbox.network.allowLocalPorts`, `modelPricing` examples).

-----

## API changes

### New Documents

#### [Apply from a link](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/enterprise-frontier-safeguards/apply-from-a-link.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/apply-from-a-link)]

How end customers apply for Enterprise Frontier Safeguards through a link you send them.

#### [Apply](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/enterprise-frontier-safeguards/apply.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/apply)]

How to apply for EFS.

#### [Offer EFS to your customers (platforms)](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/enterprise-frontier-safeguards/platforms.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/platforms)]

Beta guide for approved companies that serve Claude to their own customers: choose a setup (whole application, customer bucket, internal organization), then onboard, manage and offboard customers. Related sub-pages (all under `enterprise-frontier-safeguards/`): `platforms-amazon-bedrock`, `platforms-claude-on-google-cloud`, `platforms-customer-bucket`, `platforms-customer-bucket-set-up`, `platforms-customer-bucket-setup-files`, `platforms-eligibility-rules`, `platforms-internal-organization`, `platforms-manage-customers`, `platforms-offboard`, `platforms-onboard`, `platforms-set-up`, `platforms-status-fields-and-events`, `platforms-troubleshooting`, `platforms-whole-application`, `platforms-workspace-rules`.

#### [End customer applications](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/user-profiles/end-customer-applications.md) [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/end-customer-applications)]

Steps to let end customers apply to Anthropic directly for zero data retention (ZDR) in the Verification Portal and move their traffic after approval.

#### [Promptable offerings](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/user-profiles/promptable-offerings.md) [[Source](https://platform.claude.com/docs/en/manage-claude/user-profiles/promptable-offerings)]

How to classify an offering as promptable (open-ended instructions and output) or non-promptable. This classification determines which end customers you can serve and how many user profiles you need. Sub-pages: `promptable-offerings/examples`, `promptable-offerings/guardrails`, `promptable-offerings/requirements`.

### Changed documents

#### [Anthropic managed (Claude models on Google Cloud)](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/build-with-claude/claude-models-on-google-cloud/anthropic-managed.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed)]

* Lists EFS for customer traffic (Beta) as a supported feature. [[line 633](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/build-with-claude/claude-models-on-google-cloud/anthropic-managed.md?plain=1#L633)] [[Source](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed#messages-api-features)]

#### [CMEK coverage for Claude Enterprise](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/cmek-coverage-claude-enterprise.md) [[Source](https://platform.claude.com/docs/en/manage-claude/cmek-coverage-claude-enterprise)]

* Artifact types are now a list, and cached skill lists and saved skill approvals from connectors are documented as not encrypted with the customer's key. [[lines 13-47](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/cmek-coverage-claude-enterprise.md?plain=1#L13-L47)] [[lines 82-83](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/cmek-coverage-claude-enterprise.md?plain=1#L82-L83)] [[Source](https://platform.claude.com/docs/en/manage-claude/cmek-coverage-claude-enterprise#encrypted-with-your-key)]

#### [Release notes overview](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/release-notes/overview.md) [[Source](https://platform.claude.com/docs/en/release-notes/overview)]

* December 17: approved companies can offer Enterprise Frontier Safeguards to their own eligible customers (beta). [[line 15](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/release-notes/overview.md?plain=1#L15)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#december-17-2026)]
* November 24: data controls API in beta for setting Cloud Storage buckets and Cloud KMS keys used by EFS on Google Cloud's Agent Platform. [[line 94](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/release-notes/overview.md?plain=1#L94)] [[Source](https://platform.claude.com/docs/en/release-notes/overview#november-24-2026)]

#### Rust SDK examples (many pages)

* Rust code samples across the guides (for example `citations`, `handling-stop-reasons`, tool-use pages, `models/opus-5-5/migration-guide`, `models/sonnet-5-5/migration-guide`, and the managed-agents and manage-claude pages) now use `Client::from_env()`, `MessageCreateParams::builder()` and `#[tokio::main]` wrappers instead of positional constructors.

#### API reference (`api/api/*` beta and SDK pages)

* Deprecated `anthropic-beta` header values (such as `message-batches-2024-09-24`, `prompt-caching-2024-07-31`, `files-api-2025-04-14`, `skills-2025-10-02`) were removed from the listed beta values across the REST, CLI, Go, Java, Python, Ruby and C# references.
* The compliance activities reference was substantially rewritten.

#### [Enterprise Frontier Safeguards pages](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/manage-claude/enterprise-frontier-safeguards/overview.md) [[Source](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview)]

* `overview`, `external-storage`, `safety-cases-api` and the platform setup pages were updated to cross-reference the new platform and apply guides.

#### [Develop tests](https://github.com/gpambrozio/ClaudeDocs/blob/4714d8a21b25d339fd74eb117adc246ec9ea7440/docs-md/api/test-and-evaluate/develop-tests.md) [[Source](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)]

* Code examples were revised (largely Rust and SDK sample updates).
