# [Claude docs changes for December 19th, 2026](https://github.com/gpambrozio/ClaudeDocs/tree/45f90dcf23766e40292171b71b24a94282d6aa98) [[diff](https://github.com/gpambrozio/ClaudeDocs/commit/45f90dcf23766e40292171b71b24a94282d6aa98)]

## Executive Summary
- New **self-hosted Agent Proxy** documentation set (8 pages, public beta). The proxy runs in your network and adds saved credentials to self-hosted session requests.
- The **advisor tool is deprecated in Claude Code**. It turns off on January 5, 2027 (subscriptions and Console) and January 20, 2027 (AWS and Google Cloud managed). `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR` keeps it on.
- **Auto mode requires server-side classifier checks from February 16, 2027**. Claude Code v2.1.345 or later is needed, and gateway setups must pass the checks through.
- Claude Code **2.1.353** makes MCP skills generally available. It adds `earlier_results` in JSON output and `ctrl+x d` to deny and move on, and fixes several `/rewind`, sandbox and auto mode bugs.
- The API docs split **structured outputs** into a multi-page guide and add a **linked cloud accounts** guide.

## New Claude Code versions

### [2.1.353](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/versions/2.1.353.md)

#### New features

* Skills from MCP servers are now generally available
* Added `earlier_results` to `claude -p --output-format json`: the answers of earlier turns, when background work starts another turn
* Added `ctrl+x d` to deny a blocked site or command and go on to the next prompt
* Added image thumbnails in the fullscreen transcript (Ghostty and kitty), link-address tooltips, and a hand pointer over buttons and links in fullscreen. `CLAUDE_CODE_IMAGE_THUMBNAILS=0` turns thumbnails off
* Added retirement warnings for Claude Opus 4.1 (Bedrock retires it January 8, 2027)
* Added a Claude in Chrome section to `claude doctor`, plus warnings for Windows-style sandbox paths and for a managed `sandbox.enabled: false` that overrides your own setting
* Mods: added an `{ asApp: true }` option to `$.mcp.call` for calling app-only MCP tools

#### Major bug fixes

* Fixed an invalid managed `sandbox` value turning the sandbox on and blocking all sites on macOS (regression in 2.1.352)
* Fixed `find` commands that combine `-prune` and `-delete` deleting files in the pruned folder. Such commands are now refused
* Fixed `/rewind` overwriting or deleting files, or restoring the wrong text, after `/resume`
* Fixed `claude purge` deleting memory and files shared with similarly named projects
* Fixed Claude overwriting your saved edits to small files and notebooks
* Fixed `claude -p` and the SDK returning an empty result after a fallback model switch, and `structured_output` going missing with `--json-schema`
* Fixed a queued message, background task report or active `/goal` restarting work you had stopped on Bedrock, Vertex and Foundry
* Fixed every turn failing with a 400 error when the system prompt was only whitespace, and later messages failing after very deeply nested tool input
* Fixed several auto mode issues: safety check failures on Opus 5, MCP web tools being unused when the built-in ones are denied, repeated one-time refusals after hooks changed a call, and missing permission prompt reasons
* Fixed `SubagentStop` hooks being unable to block a subagent, and `FileChanged` hooks not firing after a Bash command ended outside the project
* Fixed `--teleport` refusing to switch to a cloud session's branch, and subagents starting in an empty folder after the start folder is renamed or removed

-----

## Claude Code changes

### New Documents

#### [self-hosted-agent-proxy](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-agent-proxy.md) [[Source](https://code.claude.com/docs/en/self-hosted-agent-proxy)]

Overview of the self-hosted Agent Proxy (public beta). It sits between self-hosted runners and the services sessions call. It checks each request with Anthropic, then adds credentials from its secrets file, its own cloud identity, or your Claude Tag bundles. The page covers the request path, where credentials come from, and its limits (needs Claude Tag, unavailable with HIPAA-type restricted compliance settings).

#### [self-hosted-agent-proxy-credentials](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-agent-proxy-credentials.md) [[Source](https://code.claude.com/docs/en/self-hosted-agent-proxy-credentials)]

How to give the proxy credentials: secret references into the proxy's YAML secrets file, cloud identity on AWS and Google Cloud, and hosts to keep out of a cloud identity entry.

#### [self-hosted-agent-proxy-data](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-agent-proxy-data.md) [[Source](https://code.claude.com/docs/en/self-hosted-agent-proxy-data)]

What the proxy sends to Anthropic: request details in each check, API call handling, GitHub traffic it relays, and credential handling.

#### [self-hosted-agent-proxy-deploy](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-agent-proxy-deploy.md) [[Source](https://code.claude.com/docs/en/self-hosted-agent-proxy-deploy)]

Deploying the proxy on a machine or a Kubernetes pod, and how runners register and poll through it.

#### [self-hosted-agent-proxy-hooks](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-agent-proxy-hooks.md) [[Source](https://code.claude.com/docs/en/self-hosted-agent-proxy-hooks)]

Request hooks that can block or answer a request before the check is sent to Anthropic.

#### [self-hosted-agent-proxy-reference](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-agent-proxy-reference.md) [[Source](https://code.claude.com/docs/en/self-hosted-agent-proxy-reference)]

Reference for the proxy's configuration, including the Anthropic hosts allowed by default.

#### [self-hosted-agent-proxy-setup](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-agent-proxy-setup.md) [[Source](https://code.claude.com/docs/en/self-hosted-agent-proxy-setup)]

Step-by-step setup guide (the longest of the set), including what setup needs from Claude Tag.

#### [self-hosted-agent-proxy-troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-agent-proxy-troubleshooting.md) [[Source](https://code.claude.com/docs/en/self-hosted-agent-proxy-troubleshooting)]

Diagnosing proxy problems.

### Changed documents

#### [advisor](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/advisor.md) [[Source](https://code.claude.com/docs/en/advisor)]

* The advisor is deprecated in Claude Code, with shutoff dates of January 5, 2027 and January 20, 2027 (v2.1.353 or later on AWS and Google Cloud managed). A single strong model via `/model` is recommended. [[lines 25-33](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/advisor.md?plain=1#L25-L33)] [[Source](https://code.claude.com/docs/en/advisor#escalate-hard-decisions-with-the-advisor-tool)]
* `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR` keeps it available after shutoff.
* The advisor needs a feature flag fetched from Anthropic unless you're on AWS or Google Cloud managed. [[line 197](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/advisor.md?plain=1#L197)] [[Source](https://code.claude.com/docs/en/advisor#requirements)]

#### [amazon-bedrock](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/amazon-bedrock.md) [[Source](https://code.claude.com/docs/en/amazon-bedrock)]

* `awsAuthRefresh` and `awsCredentialExport` are now documented in separate subsections. [[lines 169-190](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/amazon-bedrock.md?plain=1#L169-L190)] [[Source](https://code.claude.com/docs/en/amazon-bedrock#refresh-credentials-with-awsauthrefresh)]
* Claude Code switches model when Bedrock rejects the session's model as unavailable. `CLAUDE_CODE_DISABLE_MODEL_ACCESS_FALLBACK=1` disables this. [[lines 379-392](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/amazon-bedrock.md?plain=1#L379-L392)] [[Source](https://code.claude.com/docs/en/amazon-bedrock#when-a-model-is-disabled-mid-session)]
* New "Auto mode checks" section covers verifying checks and subagent limits on older models. [[lines 586-600](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/amazon-bedrock.md?plain=1#L586-L600)] [[Source](https://code.claude.com/docs/en/amazon-bedrock#auto-mode-checks)]
* Troubleshooting for AWS SSO browser tab loops. [[line 605](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/amazon-bedrock.md?plain=1#L605)] [[Source](https://code.claude.com/docs/en/amazon-bedrock#authentication-loop-with-sso-and-corporate-proxies)]

#### [auto-mode-classifier-billing](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/auto-mode-classifier-billing.md) [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing)]

* From February 16, 2027, 18:00 UTC, Claude Code stops sending its own classifier requests and ignores `CLAUDE_CODE_AUTO_MODE_SERVER=0` outside cloud sessions. [[lines 66-92](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/auto-mode-classifier-billing.md?plain=1#L66-L92)] [[Source](https://code.claude.com/docs/en/auto-mode-classifier-billing#make-the-session-eligible)]
* Steps to keep auto mode's checks: update to v2.1.345 or later, stop gateway approval prompts, and test.
* Sessions without server checks (non-Claude models, gateways that don't forward what is needed) get approval prompts or denials.

#### [env-vars](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/env-vars.md) [[Source](https://code.claude.com/docs/en/env-vars)]

* Added `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR`. [[line 321](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/env-vars.md?plain=1#L321)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]
* Updated `CLAUDE_CODE_AUTO_MODE_SERVER` description. [[line 229](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/env-vars.md?plain=1#L229)] [[Source](https://code.claude.com/docs/en/env-vars#variables)]

#### [errors](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/errors.md) [[Source](https://code.claude.com/docs/en/errors)]

* New "Auto mode needs a newer version of Claude Code" 400 error section. [[lines 3085-3099](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/errors.md?plain=1#L3085-L3099)] [[Source](https://code.claude.com/docs/en/errors#auto-mode-needs-a-newer-version-of-claude-code)]
* New error table entries for auto mode safety check end dates and advisor deprecation messages. [[line 60](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/errors.md?plain=1#L60)] [[Source](https://code.claude.com/docs/en/errors#find-your-error)]

#### [hipaa-setup](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/hipaa-setup.md) [[Source](https://code.claude.com/docs/en/hipaa-setup)]

* Substantial rewording across the page (72 lines changed).

#### [claude-models-on-google-cloud-anthropic-managed](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/claude-models-on-google-cloud-anthropic-managed.md) [[Source](https://code.claude.com/docs/en/claude-models-on-google-cloud-anthropic-managed)]

* Updates to advisor availability and setup guidance (36 lines changed).

#### [permission-modes](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/permission-modes.md) [[Source](https://code.claude.com/docs/en/permission-modes)]

* Note on keeping auto mode working from February 16, 2027. [[line 386](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/permission-modes.md?plain=1#L386)] [[Source](https://code.claude.com/docs/en/permission-modes#eliminate-permission-prompts-with-auto-mode)]
* From February 16, 2027, actions may not run if a hook adds a secret to them. Put the secret in a variable at the start of the command instead. [[lines 427-433](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/permission-modes.md?plain=1#L427-L433)] [[Source](https://code.claude.com/docs/en/permission-modes#server-side-classifier-review)]
* `bypassPermissions` also lets Claude in Chrome actions skip checks. [[line 724](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/permission-modes.md?plain=1#L724)] [[Source](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode)]

#### [plugins/mods/interface](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/plugins/mods/interface.md) [[Source](https://code.claude.com/docs/en/plugins/mods/interface)]

* New "Beside the prompt" render site (`BesidePrompt`, v2.1.331 or later, fullscreen rendering) with an example status display. [[lines 212-238](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/plugins/mods/interface.md?plain=1#L212-L238)] [[Source](https://code.claude.com/docs/en/plugins/mods/interface#pick-where-to-draw)]

#### [self-hosted-environments](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-environments.md) [[Source](https://code.claude.com/docs/en/self-hosted-environments)]

* The self-hosted Agent Proxy is added as a recommended fourth part, with a network-paths section and diagram. [[lines 40-44](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-environments.md?plain=1#L40-L44)] [[lines 148-160](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-environments.md?plain=1#L148-L160)] [[Source](https://code.claude.com/docs/en/self-hosted-environments#how-self-hosted-environments-work)]
* The data note says Anthropic also receives the proxy's checks and relayed GitHub traffic. [[line 167](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-environments.md?plain=1#L167)] [[Source](https://code.claude.com/docs/en/self-hosted-environments#what-stays-on-your-infrastructure)]

#### [self-hosted-environments-configuration](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/self-hosted-environments-configuration.md) [[Source](https://code.claude.com/docs/en/self-hosted-environments-configuration)]

* Added Agent Proxy configuration details (26 lines changed). The same applies to the **deploy**, **identity** and **reference** self-hosted pages.

#### [ship-command](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/ship-command.md) [[Source](https://code.claude.com/docs/en/ship-command)]

* During a watch, Claude Code blocks direct `gh`/`git` commands that merge, approve, enable auto-merge or force-push when Claude acts without a message from you. It also limits Claude's commands to a short list and refuses connectors, `WebFetch` and `WebSearch`. `/ship terms` shows the limits. [[line 251](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/ship-command.md?plain=1#L251)] [[Source](https://code.claude.com/docs/en/ship-command#what-claude-code-blocks-during-a-watch)]
* Self-hosted GitLab and Bitbucket Data Center connections now document token dialogs, a trust warning, and where credentials are stored. [[lines 82-99](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/ship-command.md?plain=1#L82-L99)] [[lines 304-306](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/ship-command.md?plain=1#L304-L306)] [[Source](https://code.claude.com/docs/en/ship-command#sign-in-to-your-code-host)]

#### [workflows](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/workflows.md) [[Source](https://code.claude.com/docs/en/workflows)]

* From February 16, 2027, a subagent's `schema` must stay within 4,096 characters (excluding descriptions) to start in auto mode. Otherwise the call resolves to `null`. [[line 331](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/claude-code/workflows.md?plain=1#L331)] [[Source](https://code.claude.com/docs/en/workflows#what-the-saved-script-looks-like)]

#### Other changed Claude Code documents

Minor edits and cross-reference updates: approvals-classifiers, channels-reference, claude-apps-gateway, claude-platform-on-aws, claude-projects, cli-reference, cloud-environments (errors for blocked Claude API calls behind the proxy), commands, computer-use, costs, desktop, feature-availability, glossary, llm-gateway-protocol, mcp, model-config, permissions, platforms, plugins/cli-reference, plugins/loading, plugins/manifest-reference, plugins/security, pr-steward-setup, scheduled-tasks, settings-reference, ship-command-troubleshooting.

-----

## API changes

### New Documents

#### [build-with-claude/structured-outputs/classify-content](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs/classify-content.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/classify-content)]

Guide to sorting content into categories with structured outputs.

#### [build-with-claude/structured-outputs/combine-with-strict-tool-use](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs/combine-with-strict-tool-use.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/combine-with-strict-tool-use)]

Using JSON outputs and strict tool use together in the same request.

#### [build-with-claude/structured-outputs/extract-data](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs/extract-data.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/extract-data)]

Extracting structured data from text or images.

#### [build-with-claude/structured-outputs/format-api-responses](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs/format-api-responses.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/format-api-responses)]

Producing structured reports and formatting API responses.

#### [build-with-claude/structured-outputs/raw-json-schema](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs/raw-json-schema.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/raw-json-schema)]

Passing a raw JSON schema through `output_config.format`.

#### [build-with-claude/structured-outputs/schema-rules](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs/schema-rules.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/schema-rules)]

Supported JSON Schema features, property order, complexity limits and schema caching.

#### [build-with-claude/structured-outputs/sdk-helpers](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs/sdk-helpers.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/sdk-helpers)]

Defining schemas as language-native types with SDK helpers.

#### [build-with-claude/structured-outputs/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)]

What to do when a response doesn't match your schema.

#### [manage-claude/linked-cloud-accounts](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/manage-claude/linked-cloud-accounts.md) [[Source](https://platform.claude.com/docs/en/manage-claude/linked-cloud-accounts)]

Explains linking AWS, Google Cloud or Azure accounts so Anthropic programs apply there, or so user profile IDs can be sent. It lists exceptions: Microsoft Foundry is linked by your Anthropic account team, and Enterprise Frontier Safeguards or ZDR on Bedrock start from AWS.

#### [manage-claude/linked-cloud-accounts/setup](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/manage-claude/linked-cloud-accounts/setup.md) [[Source](https://platform.claude.com/docs/en/manage-claude/linked-cloud-accounts/setup)]

Setup steps for linking cloud accounts.

#### [manage-claude/linked-cloud-accounts/troubleshooting](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/manage-claude/linked-cloud-accounts/troubleshooting.md) [[Source](https://platform.claude.com/docs/en/manage-claude/linked-cloud-accounts/troubleshooting)]

Troubleshooting linked cloud accounts.

### Changed documents

#### [agents-and-tools/tool-use/advisor-tool](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/agents-and-tools/tool-use/advisor-tool.md) [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)]

* Documents the two result variants. `advisor_result` is plaintext (Opus 4.8, 4.7, 4.6, Sonnet 5, Sonnet 4.6) and `advisor_redacted_result` is encrypted (all other advisors). [[lines 404-441](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/agents-and-tools/tool-use/advisor-tool.md?plain=1#L404-L441)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#result-variants)]
* New "Forcing an advisor call" section: use `tool_choice`. It returns 400 for executors that reject forced tool use or with manual extended thinking. [[line 1433](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/agents-and-tools/tool-use/advisor-tool.md?plain=1#L1433)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#forcing-an-advisor-call)]
* Nudge guidance with measured effects: Haiku 4.5 pass rates rose about 7 points, Sonnet showed no change, and Opus fell slightly. Advice on timing. [[lines 835-840](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/agents-and-tools/tool-use/advisor-tool.md?plain=1#L835-L840)] [[lines 1425-1431](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/agents-and-tools/tool-use/advisor-tool.md?plain=1#L1425-L1431)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#mid-conversation-nudge-for-under-calling-executors)]
* Availability is split per platform (Claude API, Claude Platform on AWS, Google Cloud anthropic-managed) and per API (Messages and Managed Agents). [[lines 2285-2306](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/agents-and-tools/tool-use/advisor-tool.md?plain=1#L2285-L2306)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#api-support)]
* The advisor is lower-cost-executor plus higher-intelligence-advisor, and the transcript it reads is described. Lower effort can reduce advisor calls. [[line 2044](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/agents-and-tools/tool-use/advisor-tool.md?plain=1#L2044)] [[Source](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#pairing-with-effort-settings)]

#### [about-claude/pricing](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/about-claude/pricing.md) [[Source](https://platform.claude.com/docs/en/about-claude/pricing)]

* The prompt caching and fast mode sections are reorganized. Cache read costs 0.025x to 0.1x base input price, and the 5-minute cache pays off after one read and the 1-hour cache after two. [[lines 136-156](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/about-claude/pricing.md?plain=1#L136-L156)] [[Source](https://platform.claude.com/docs/en/about-claude/pricing#prompt-caching)]
* Fast mode: up to 2.5x output speed, research preview for Opus 5, not available with Batch, and Google managed pricing is set by Google. [[lines 174-187](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/about-claude/pricing.md?plain=1#L174-L187)] [[Source](https://platform.claude.com/docs/en/about-claude/pricing#fast-mode-pricing)]

#### [about-claude/model-deprecations](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/about-claude/model-deprecations.md) [[Source](https://platform.claude.com/docs/en/about-claude/model-deprecations)]

* Pointers added to which retirement dates apply on platforms other than the Claude API. [[line 113](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/about-claude/model-deprecations.md?plain=1#L113)] [[Source](https://platform.claude.com/docs/en/about-claude/model-deprecations#2026-11-23-claude-opus-45-model)]

#### [build-with-claude/structured-outputs](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs.md) [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)]

* Restructured into a shorter overview with "When to use" and "How it works" sections, linking to the new subpages. The response schema applies only to Claude's direct output, not to tool calls or thinking. [[lines 41-68](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/build-with-claude/structured-outputs.md?plain=1#L41-L68)] [[Source](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)]

#### Tool use docs (agents-and-tools/tool-use/*)

* Broad edits to advisor, async-tools, browser-use-sdk, browser-use-tool, computer-use-tool, define-tools, tool-runner, tool-search-tool, web-fetch-tool, web-search-tool and others, plus agent-skills pages and the mcp-tunnels overview. Most are wording and cross-reference updates.

#### Managed Agents, build-with-claude, manage-claude, models and SDK docs

* Wide-ranging edits across managed-agents/*, build-with-claude/* (compaction, thinking, prompt caching, effort, fast mode, prompting guides), manage-claude/* (compliance, CMEK, Enterprise Frontier Safeguards, user profiles), models/* (migration guides and overviews), cli-sdks-libraries/*, model choice guides, release-notes/overview and home. Most are wording or link restructuring.

#### API reference (api/api/beta/*)

* The beta header list gains `"mcp-client-2026-11-21"` across many Bedrock, memory store, session, thread and compliance endpoint pages.
* MCP tool result content is now typed as text or image blocks (`BetaMCPToolResultImageBlock`) in compliance review items. [[line 1089](https://github.com/gpambrozio/ClaudeDocs/blob/45f90dcf23766e40292171b71b24a94282d6aa98/docs-md/api/api/beta/compliance/review/items/retrieve.md?plain=1#L1089)] [[Source](https://platform.claude.com/docs/en/api/beta/compliance/review/items/retrieve#returns)]
* Usage and cost analytics endpoints: the `product` description now says it can be null on unattributable grouped rows, and lists the known surfaces.
