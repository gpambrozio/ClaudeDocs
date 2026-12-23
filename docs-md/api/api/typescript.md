# TypeScript API Reference

---
title: TypeScript API Reference
url: https://platform.claude.com/docs/en/api/typescript
---

# TypeScript API Reference

## [Shared](/docs/en/api/typescript/$shared.md)

## [Messages](/docs/en/api/typescript/messages.md)

- [Create a Message](/docs/en/api/typescript/messages/create.md)

- [Count tokens in a Message](/docs/en/api/typescript/messages/count_tokens.md)

- [Batches](/docs/en/api/typescript/messages/batches.md)

  - [Create a Message Batch](/docs/en/api/typescript/messages/batches/create.md)

  - [Retrieve a Message Batch](/docs/en/api/typescript/messages/batches/retrieve.md)

  - [List Message Batches](/docs/en/api/typescript/messages/batches/list.md)

  - [Cancel a Message Batch](/docs/en/api/typescript/messages/batches/cancel.md)

  - [Delete a Message Batch](/docs/en/api/typescript/messages/batches/delete.md)

  - [Retrieve Message Batch results](/docs/en/api/typescript/messages/batches/results.md)

## [Models](/docs/en/api/typescript/models.md)

- [List Models](/docs/en/api/typescript/models/list.md)

- [Get a Model](/docs/en/api/typescript/models/retrieve.md)

## [Files](/docs/en/api/typescript/files.md)

- [Upload File](/docs/en/api/typescript/files/upload.md)

- [List Files](/docs/en/api/typescript/files/list.md)

- [Download File](/docs/en/api/typescript/files/download.md)

- [Get File Metadata](/docs/en/api/typescript/files/retrieve_metadata.md)

- [Delete File](/docs/en/api/typescript/files/delete.md)

## [Skills](/docs/en/api/typescript/skills.md)

- [Create Skill](/docs/en/api/typescript/skills/create.md)

- [List Skills](/docs/en/api/typescript/skills/list.md)

- [Get Skill](/docs/en/api/typescript/skills/retrieve.md)

- [Delete Skill](/docs/en/api/typescript/skills/delete.md)

- [Versions](/docs/en/api/typescript/skills/versions.md)

  - [Create Skill Version](/docs/en/api/typescript/skills/versions/create.md)

  - [List Skill Versions](/docs/en/api/typescript/skills/versions/list.md)

  - [Get Skill Version](/docs/en/api/typescript/skills/versions/retrieve.md)

  - [Delete Skill Version](/docs/en/api/typescript/skills/versions/delete.md)

## [User Profiles](/docs/en/api/typescript/user_profiles.md)

- [Create User Profile](/docs/en/api/typescript/user_profiles/create.md)

- [List User Profiles](/docs/en/api/typescript/user_profiles/list.md)

- [Get User Profile](/docs/en/api/typescript/user_profiles/retrieve.md)

- [Update User Profile](/docs/en/api/typescript/user_profiles/update.md)

- [Delete User Profile](/docs/en/api/typescript/user_profiles/delete.md)

- [Action URLs](/docs/en/api/typescript/user_profiles/action_urls.md)

  - [Create Action URL](/docs/en/api/typescript/user_profiles/action_urls/create.md)

## [Organization](/docs/en/api/typescript/organization.md)

- [Get Current Organization](/docs/en/api/typescript/organization/retrieve.md)

- [API Keys](/docs/en/api/typescript/organization/api_keys.md)

  - [List API Keys](/docs/en/api/typescript/organization/api_keys/list.md)

  - [Retrieve API Key (Admin API)](/docs/en/api/typescript/organization/api_keys/retrieve.md)

  - [Update API Key](/docs/en/api/typescript/organization/api_keys/update.md)

- [External Keys](/docs/en/api/typescript/organization/external_keys.md)

  - [Create External Key](/docs/en/api/typescript/organization/external_keys/create.md)

  - [List External Keys](/docs/en/api/typescript/organization/external_keys/list.md)

  - [Get External Key](/docs/en/api/typescript/organization/external_keys/retrieve.md)

  - [Update External Key](/docs/en/api/typescript/organization/external_keys/update.md)

  - [Delete External Key](/docs/en/api/typescript/organization/external_keys/delete.md)

  - [Validate External Key](/docs/en/api/typescript/organization/external_keys/validate.md)

- [Federation](/docs/en/api/typescript/organization/federation.md)

  - [Issuers](/docs/en/api/typescript/organization/federation/issuers.md)

    - [Create Federation Issuer](/docs/en/api/typescript/organization/federation/issuers/create.md)

    - [List Federation Issuers](/docs/en/api/typescript/organization/federation/issuers/list.md)

    - [Get Federation Issuer](/docs/en/api/typescript/organization/federation/issuers/retrieve.md)

    - [Update Federation Issuer](/docs/en/api/typescript/organization/federation/issuers/update.md)

    - [Archive Federation Issuer](/docs/en/api/typescript/organization/federation/issuers/archive.md)

  - [Rules](/docs/en/api/typescript/organization/federation/rules.md)

    - [Create Federation Rule](/docs/en/api/typescript/organization/federation/rules/create.md)

    - [List Federation Rules](/docs/en/api/typescript/organization/federation/rules/list.md)

    - [Get Federation Rule](/docs/en/api/typescript/organization/federation/rules/retrieve.md)

    - [Update Federation Rule](/docs/en/api/typescript/organization/federation/rules/update.md)

    - [Archive Federation Rule](/docs/en/api/typescript/organization/federation/rules/archive.md)

    - [Workspaces](/docs/en/api/typescript/organization/federation/rules/workspaces.md)

      - [Add Federation Rule Workspace](/docs/en/api/typescript/organization/federation/rules/workspaces/add.md)

      - [List Federation Rule Workspaces](/docs/en/api/typescript/organization/federation/rules/workspaces/list.md)

      - [Remove Federation Rule Workspace](/docs/en/api/typescript/organization/federation/rules/workspaces/remove.md)

- [Invites](/docs/en/api/typescript/organization/invites.md)

  - [Create Invite](/docs/en/api/typescript/organization/invites/create.md)

  - [List Invites](/docs/en/api/typescript/organization/invites/list.md)

  - [Get Invite](/docs/en/api/typescript/organization/invites/retrieve.md)

  - [Delete Invite](/docs/en/api/typescript/organization/invites/delete.md)

- [Service Accounts](/docs/en/api/typescript/organization/service_accounts.md)

  - [Create Service Account](/docs/en/api/typescript/organization/service_accounts/create.md)

  - [List Service Accounts](/docs/en/api/typescript/organization/service_accounts/list.md)

  - [Get Service Account](/docs/en/api/typescript/organization/service_accounts/retrieve.md)

  - [Update Service Account](/docs/en/api/typescript/organization/service_accounts/update.md)

  - [Archive Service Account](/docs/en/api/typescript/organization/service_accounts/archive.md)

  - [Workspaces](/docs/en/api/typescript/organization/service_accounts/workspaces.md)

    - [Add Workspace To Service Account](/docs/en/api/typescript/organization/service_accounts/workspaces/add.md)

    - [List Workspaces For Service Account](/docs/en/api/typescript/organization/service_accounts/workspaces/list.md)

    - [Remove Workspace From Service Account](/docs/en/api/typescript/organization/service_accounts/workspaces/remove.md)

- [Users](/docs/en/api/typescript/organization/users.md)

  - [List Users](/docs/en/api/typescript/organization/users/list.md)

  - [Get User](/docs/en/api/typescript/organization/users/retrieve.md)

  - [Update User](/docs/en/api/typescript/organization/users/update.md)

  - [Remove User](/docs/en/api/typescript/organization/users/remove.md)

- [Workspaces](/docs/en/api/typescript/organization/workspaces.md)

  - [List Workspaces](/docs/en/api/typescript/organization/workspaces/list.md)

  - [Create Workspace](/docs/en/api/typescript/organization/workspaces/create.md)

  - [Get Workspace](/docs/en/api/typescript/organization/workspaces/retrieve.md)

  - [Update Workspace](/docs/en/api/typescript/organization/workspaces/update.md)

  - [Archive Workspace](/docs/en/api/typescript/organization/workspaces/archive.md)

  - [Rate Limits](/docs/en/api/typescript/organization/workspaces/rate_limits.md)

    - [List Workspace Rate Limits](/docs/en/api/typescript/organization/workspaces/rate_limits/list.md)

    - [Set Workspace Rate Limits](/docs/en/api/typescript/organization/workspaces/rate_limits/update.md)

  - [Members](/docs/en/api/typescript/organization/workspaces/members.md)

    - [List Workspace Members](/docs/en/api/typescript/organization/workspaces/members/list.md)

    - [Create Workspace Member](/docs/en/api/typescript/organization/workspaces/members/add.md)

    - [Get Workspace Member](/docs/en/api/typescript/organization/workspaces/members/retrieve.md)

    - [Update Workspace Member](/docs/en/api/typescript/organization/workspaces/members/update.md)

    - [Delete Workspace Member](/docs/en/api/typescript/organization/workspaces/members/remove.md)

  - [Service Accounts](/docs/en/api/typescript/organization/workspaces/service_accounts.md)

    - [List Service Account Workspace Members](/docs/en/api/typescript/organization/workspaces/service_accounts/list.md)

    - [Create Service Account Workspace Member](/docs/en/api/typescript/organization/workspaces/service_accounts/add.md)

    - [Get Service Account Workspace Member](/docs/en/api/typescript/organization/workspaces/service_accounts/retrieve.md)

    - [Update Service Account Workspace Member](/docs/en/api/typescript/organization/workspaces/service_accounts/update.md)

    - [Delete Service Account Workspace Member](/docs/en/api/typescript/organization/workspaces/service_accounts/remove.md)

- [Rate Limits](/docs/en/api/typescript/organization/rate_limits.md)

  - [List Organization Rate Limits](/docs/en/api/typescript/organization/rate_limits/list.md)

- [Compliance Settings](/docs/en/api/typescript/organization/compliance_settings.md)

  - [Get Compliance Settings](/docs/en/api/typescript/organization/compliance_settings/retrieve.md)

  - [Update Compliance Settings](/docs/en/api/typescript/organization/compliance_settings/update.md)

- [Analytics](/docs/en/api/typescript/organization/analytics.md)

  - [Summaries](/docs/en/api/typescript/organization/analytics/summaries.md)

    - [Get Activity Summaries](/docs/en/api/typescript/organization/analytics/summaries/list.md)

  - [Users](/docs/en/api/typescript/organization/analytics/users.md)

    - [List User Activity](/docs/en/api/typescript/organization/analytics/users/list.md)

  - [Apps](/docs/en/api/typescript/organization/analytics/apps.md)

    - [Chat](/docs/en/api/typescript/organization/analytics/apps/chat.md)

      - [Projects](/docs/en/api/typescript/organization/analytics/apps/chat/projects.md)

        - [Get Chat Project Usage](/docs/en/api/typescript/organization/analytics/apps/chat/projects/list.md)

  - [Connectors](/docs/en/api/typescript/organization/analytics/connectors.md)

    - [Get Connector Usage](/docs/en/api/typescript/organization/analytics/connectors/list.md)

  - [Plugins](/docs/en/api/typescript/organization/analytics/plugins.md)

    - [Get Plugin Usage](/docs/en/api/typescript/organization/analytics/plugins/list.md)

  - [Skills](/docs/en/api/typescript/organization/analytics/skills.md)

    - [Get Skill Usage](/docs/en/api/typescript/organization/analytics/skills/list.md)

  - [Artifacts](/docs/en/api/typescript/organization/analytics/artifacts.md)

    - [Get Artifact Activity](/docs/en/api/typescript/organization/analytics/artifacts/list.md)

- [Spend Limits](/docs/en/api/typescript/organization/spend_limits.md)

  - [Effective](/docs/en/api/typescript/organization/spend_limits/effective.md)

    - [List Effective Spend Limits](/docs/en/api/typescript/organization/spend_limits/effective/list.md)

  - [Increase Requests](/docs/en/api/typescript/organization/spend_limits/increase_requests.md)

    - [List Spend Limit Increase Requests](/docs/en/api/typescript/organization/spend_limits/increase_requests/list.md)

    - [Get Spend Limit Increase Request](/docs/en/api/typescript/organization/spend_limits/increase_requests/retrieve.md)

    - [Approve Spend Limit Increase Request](/docs/en/api/typescript/organization/spend_limits/increase_requests/approve.md)

    - [Deny Spend Limit Increase Request](/docs/en/api/typescript/organization/spend_limits/increase_requests/deny.md)

- [RBAC Groups](/docs/en/api/typescript/organization/rbac_groups.md)

  - [Create RBAC Group](/docs/en/api/typescript/organization/rbac_groups/create.md)

  - [List RBAC Groups](/docs/en/api/typescript/organization/rbac_groups/list.md)

  - [Get RBAC Group](/docs/en/api/typescript/organization/rbac_groups/retrieve.md)

  - [Update RBAC Group](/docs/en/api/typescript/organization/rbac_groups/update.md)

  - [Delete RBAC Group](/docs/en/api/typescript/organization/rbac_groups/delete.md)

  - [Members](/docs/en/api/typescript/organization/rbac_groups/members.md)

    - [List RBAC Group Members](/docs/en/api/typescript/organization/rbac_groups/members/list.md)

    - [Add RBAC Group Member](/docs/en/api/typescript/organization/rbac_groups/members/add.md)

    - [Remove RBAC Group Member](/docs/en/api/typescript/organization/rbac_groups/members/remove.md)

- [RBAC Roles](/docs/en/api/typescript/organization/rbac_roles.md)

  - [List RBAC Roles](/docs/en/api/typescript/organization/rbac_roles/list.md)

  - [Get RBAC Role](/docs/en/api/typescript/organization/rbac_roles/retrieve.md)

  - [Permissions](/docs/en/api/typescript/organization/rbac_roles/permissions.md)

    - [List RBAC Role Permissions](/docs/en/api/typescript/organization/rbac_roles/permissions/list.md)

- [Plugins](/docs/en/api/typescript/organization/plugins.md)

  - [Create Plugin](/docs/en/api/typescript/organization/plugins/create.md)

  - [Get Plugin](/docs/en/api/typescript/organization/plugins/retrieve.md)

  - [Update Plugin](/docs/en/api/typescript/organization/plugins/update.md)

  - [List Plugins](/docs/en/api/typescript/organization/plugins/list.md)

  - [Delete Plugin](/docs/en/api/typescript/organization/plugins/delete.md)

  - [Versions](/docs/en/api/typescript/organization/plugins/versions.md)

    - [Create Plugin Version](/docs/en/api/typescript/organization/plugins/versions/create.md)

    - [List Plugin Versions](/docs/en/api/typescript/organization/plugins/versions/list.md)

    - [Get Plugin Version](/docs/en/api/typescript/organization/plugins/versions/retrieve.md)

    - [Download Plugin Version Archive](/docs/en/api/typescript/organization/plugins/versions/download.md)

  - [Installation Settings](/docs/en/api/typescript/organization/plugins/installation_settings.md)

    - [List Plugin Installation Settings](/docs/en/api/typescript/organization/plugins/installation_settings/list.md)

    - [Set Plugin Installation Setting](/docs/en/api/typescript/organization/plugins/installation_settings/update.md)

    - [Remove Plugin Installation Setting](/docs/en/api/typescript/organization/plugins/installation_settings/remove.md)

  - [Shares](/docs/en/api/typescript/organization/plugins/shares.md)

    - [List Plugin Shares](/docs/en/api/typescript/organization/plugins/shares/list.md)

- [Plugin Marketplaces](/docs/en/api/typescript/organization/plugin_marketplaces.md)

  - [List Plugin Marketplaces](/docs/en/api/typescript/organization/plugin_marketplaces/list.md)

  - [Get Plugin Marketplace](/docs/en/api/typescript/organization/plugin_marketplaces/retrieve.md)

  - [Update Plugin Marketplace](/docs/en/api/typescript/organization/plugin_marketplaces/update.md)

  - [Validate Plugin Marketplace Repository](/docs/en/api/typescript/organization/plugin_marketplaces/validate_repository.md)

  - [Validate Plugin Marketplace Archive](/docs/en/api/typescript/organization/plugin_marketplaces/validate_archive.md)

- [Telemetry Destinations](/docs/en/api/typescript/organization/telemetry_destinations.md)

  - [Create a Telemetry Destination](/docs/en/api/typescript/organization/telemetry_destinations/create.md)

  - [List Telemetry Destinations](/docs/en/api/typescript/organization/telemetry_destinations/list.md)

  - [Retrieve a Telemetry Destination](/docs/en/api/typescript/organization/telemetry_destinations/retrieve.md)

  - [Update a Telemetry Destination](/docs/en/api/typescript/organization/telemetry_destinations/update.md)

  - [Delete a Telemetry Destination](/docs/en/api/typescript/organization/telemetry_destinations/delete.md)

  - [Test a Telemetry Destination](/docs/en/api/typescript/organization/telemetry_destinations/test.md)

  - [Workspaces](/docs/en/api/typescript/organization/telemetry_destinations/workspaces.md)

    - [List Telemetry Destination Workspaces](/docs/en/api/typescript/organization/telemetry_destinations/workspaces/list.md)

    - [Add a Telemetry Destination Workspace](/docs/en/api/typescript/organization/telemetry_destinations/workspaces/add.md)

    - [Remove a Telemetry Destination Workspace](/docs/en/api/typescript/organization/telemetry_destinations/workspaces/remove.md)

- [Academy](/docs/en/api/typescript/organization/academy.md)

  - [Enrollments](/docs/en/api/typescript/organization/academy/enrollments.md)

    - [List Academy Enrollments](/docs/en/api/typescript/organization/academy/enrollments/list.md)

## [Beta](/docs/en/api/typescript/beta.md)

- [Models](/docs/en/api/typescript/beta/models.md)

  - [List Models](/docs/en/api/typescript/beta/models/list.md)

  - [Get a Model](/docs/en/api/typescript/beta/models/retrieve.md)

- [Messages](/docs/en/api/typescript/beta/messages.md)

  - [Create a Message](/docs/en/api/typescript/beta/messages/create.md)

  - [Count tokens in a Message](/docs/en/api/typescript/beta/messages/count_tokens.md)

  - [Batches](/docs/en/api/typescript/beta/messages/batches.md)

    - [Create a Message Batch](/docs/en/api/typescript/beta/messages/batches/create.md)

    - [Retrieve a Message Batch](/docs/en/api/typescript/beta/messages/batches/retrieve.md)

    - [List Message Batches](/docs/en/api/typescript/beta/messages/batches/list.md)

    - [Cancel a Message Batch](/docs/en/api/typescript/beta/messages/batches/cancel.md)

    - [Delete a Message Batch](/docs/en/api/typescript/beta/messages/batches/delete.md)

    - [Retrieve Message Batch results](/docs/en/api/typescript/beta/messages/batches/results.md)

- [Agents](/docs/en/api/typescript/beta/agents.md)

  - [Create Agent](/docs/en/api/typescript/beta/agents/create.md)

  - [List Agents](/docs/en/api/typescript/beta/agents/list.md)

  - [Get Agent](/docs/en/api/typescript/beta/agents/retrieve.md)

  - [Update Agent](/docs/en/api/typescript/beta/agents/update.md)

  - [Archive Agent](/docs/en/api/typescript/beta/agents/archive.md)

  - [Versions](/docs/en/api/typescript/beta/agents/versions.md)

    - [List Agent Versions](/docs/en/api/typescript/beta/agents/versions/list.md)

- [Environments](/docs/en/api/typescript/beta/environments.md)

  - [Create Environment](/docs/en/api/typescript/beta/environments/create.md)

  - [List Environments](/docs/en/api/typescript/beta/environments/list.md)

  - [Get Environment](/docs/en/api/typescript/beta/environments/retrieve.md)

  - [Update Environment](/docs/en/api/typescript/beta/environments/update.md)

  - [Delete Environment](/docs/en/api/typescript/beta/environments/delete.md)

  - [Archive Environment](/docs/en/api/typescript/beta/environments/archive.md)

  - [Work](/docs/en/api/typescript/beta/environments/work.md)

    - [Get Work Item](/docs/en/api/typescript/beta/environments/work/retrieve.md)

    - [Poll for Work](/docs/en/api/typescript/beta/environments/work/poll.md)

    - [Acknowledge Work](/docs/en/api/typescript/beta/environments/work/ack.md)

    - [Record Heartbeat](/docs/en/api/typescript/beta/environments/work/heartbeat.md)

    - [Stop Work](/docs/en/api/typescript/beta/environments/work/stop.md)

    - [List Work Items](/docs/en/api/typescript/beta/environments/work/list.md)

    - [Update Work Item](/docs/en/api/typescript/beta/environments/work/update.md)

    - [Get Queue Statistics](/docs/en/api/typescript/beta/environments/work/stats.md)

- [Sessions](/docs/en/api/typescript/beta/sessions.md)

  - [Create Session](/docs/en/api/typescript/beta/sessions/create.md)

  - [List Sessions](/docs/en/api/typescript/beta/sessions/list.md)

  - [Get Session](/docs/en/api/typescript/beta/sessions/retrieve.md)

  - [Update Session](/docs/en/api/typescript/beta/sessions/update.md)

  - [Delete Session](/docs/en/api/typescript/beta/sessions/delete.md)

  - [Archive Session](/docs/en/api/typescript/beta/sessions/archive.md)

  - [Events](/docs/en/api/typescript/beta/sessions/events.md)

    - [List Events](/docs/en/api/typescript/beta/sessions/events/list.md)

    - [Send Events](/docs/en/api/typescript/beta/sessions/events/send.md)

    - [Stream Events](/docs/en/api/typescript/beta/sessions/events/stream.md)

  - [Resources](/docs/en/api/typescript/beta/sessions/resources.md)

    - [Add Session Resource](/docs/en/api/typescript/beta/sessions/resources/add.md)

    - [List Session Resources](/docs/en/api/typescript/beta/sessions/resources/list.md)

    - [Get Session Resource](/docs/en/api/typescript/beta/sessions/resources/retrieve.md)

    - [Update Session Resource](/docs/en/api/typescript/beta/sessions/resources/update.md)

    - [Delete Session Resource](/docs/en/api/typescript/beta/sessions/resources/delete.md)

  - [Threads](/docs/en/api/typescript/beta/sessions/threads.md)

    - [List Session Threads](/docs/en/api/typescript/beta/sessions/threads/list.md)

    - [Get Session Thread](/docs/en/api/typescript/beta/sessions/threads/retrieve.md)

    - [Archive Session Thread](/docs/en/api/typescript/beta/sessions/threads/archive.md)

    - [Events](/docs/en/api/typescript/beta/sessions/threads/events.md)

      - [List Session Thread Events](/docs/en/api/typescript/beta/sessions/threads/events/list.md)

      - [Stream Session Thread Events](/docs/en/api/typescript/beta/sessions/threads/events/stream.md)

- [Deployments](/docs/en/api/typescript/beta/deployments.md)

  - [Create Deployment](/docs/en/api/typescript/beta/deployments/create.md)

  - [List Deployments](/docs/en/api/typescript/beta/deployments/list.md)

  - [Get Deployment](/docs/en/api/typescript/beta/deployments/retrieve.md)

  - [Update Deployment](/docs/en/api/typescript/beta/deployments/update.md)

  - [Archive Deployment](/docs/en/api/typescript/beta/deployments/archive.md)

  - [Run Deployment Now](/docs/en/api/typescript/beta/deployments/run.md)

  - [Pause Deployment](/docs/en/api/typescript/beta/deployments/pause.md)

  - [Unpause Deployment](/docs/en/api/typescript/beta/deployments/unpause.md)

- [Deployment Runs](/docs/en/api/typescript/beta/deployment_runs.md)

  - [List Deployment Runs](/docs/en/api/typescript/beta/deployment_runs/list.md)

  - [Get Deployment Run](/docs/en/api/typescript/beta/deployment_runs/retrieve.md)

- [Vaults](/docs/en/api/typescript/beta/vaults.md)

  - [Create a Vault](/docs/en/api/typescript/beta/vaults/create.md)

  - [List Vaults](/docs/en/api/typescript/beta/vaults/list.md)

  - [Retrieve a Vault](/docs/en/api/typescript/beta/vaults/retrieve.md)

  - [Update a Vault](/docs/en/api/typescript/beta/vaults/update.md)

  - [Delete a Vault](/docs/en/api/typescript/beta/vaults/delete.md)

  - [Archive a Vault](/docs/en/api/typescript/beta/vaults/archive.md)

  - [Credentials](/docs/en/api/typescript/beta/vaults/credentials.md)

    - [Create a Credential](/docs/en/api/typescript/beta/vaults/credentials/create.md)

    - [List Credentials](/docs/en/api/typescript/beta/vaults/credentials/list.md)

    - [Retrieve a Credential](/docs/en/api/typescript/beta/vaults/credentials/retrieve.md)

    - [Update a Credential](/docs/en/api/typescript/beta/vaults/credentials/update.md)

    - [Delete a Credential](/docs/en/api/typescript/beta/vaults/credentials/delete.md)

    - [Archive a Credential](/docs/en/api/typescript/beta/vaults/credentials/archive.md)

    - [Validate an MCP OAuth Credential](/docs/en/api/typescript/beta/vaults/credentials/mcp_oauth_validate.md)

- [Memory Stores](/docs/en/api/typescript/beta/memory_stores.md)

  - [Create a Memory Store](/docs/en/api/typescript/beta/memory_stores/create.md)

  - [List Memory Stores](/docs/en/api/typescript/beta/memory_stores/list.md)

  - [Retrieve a Memory Store](/docs/en/api/typescript/beta/memory_stores/retrieve.md)

  - [Update a Memory Store](/docs/en/api/typescript/beta/memory_stores/update.md)

  - [Delete a Memory Store](/docs/en/api/typescript/beta/memory_stores/delete.md)

  - [Archive a Memory Store](/docs/en/api/typescript/beta/memory_stores/archive.md)

  - [Memories](/docs/en/api/typescript/beta/memory_stores/memories.md)

    - [Create a Memory](/docs/en/api/typescript/beta/memory_stores/memories/create.md)

    - [List Memories](/docs/en/api/typescript/beta/memory_stores/memories/list.md)

    - [Retrieve a Memory](/docs/en/api/typescript/beta/memory_stores/memories/retrieve.md)

    - [Update a Memory](/docs/en/api/typescript/beta/memory_stores/memories/update.md)

    - [Delete a Memory](/docs/en/api/typescript/beta/memory_stores/memories/delete.md)

  - [Memory Versions](/docs/en/api/typescript/beta/memory_stores/memory_versions.md)

    - [List Memory Versions](/docs/en/api/typescript/beta/memory_stores/memory_versions/list.md)

    - [Retrieve a Memory Version](/docs/en/api/typescript/beta/memory_stores/memory_versions/retrieve.md)

    - [Redact a Memory Version](/docs/en/api/typescript/beta/memory_stores/memory_versions/redact.md)

- [Files](/docs/en/api/typescript/beta/files.md)

  - [Upload File](/docs/en/api/typescript/beta/files/upload.md)

  - [List Files](/docs/en/api/typescript/beta/files/list.md)

  - [Download File](/docs/en/api/typescript/beta/files/download.md)

  - [Get File Metadata](/docs/en/api/typescript/beta/files/retrieve_metadata.md)

  - [Delete File](/docs/en/api/typescript/beta/files/delete.md)

- [Skills](/docs/en/api/typescript/beta/skills.md)

  - [Create Skill](/docs/en/api/typescript/beta/skills/create.md)

  - [List Skills](/docs/en/api/typescript/beta/skills/list.md)

  - [Get Skill](/docs/en/api/typescript/beta/skills/retrieve.md)

  - [Delete Skill](/docs/en/api/typescript/beta/skills/delete.md)

  - [Versions](/docs/en/api/typescript/beta/skills/versions.md)

    - [Create Skill Version](/docs/en/api/typescript/beta/skills/versions/create.md)

    - [List Skill Versions](/docs/en/api/typescript/beta/skills/versions/list.md)

    - [Download Skill Version Content](/docs/en/api/typescript/beta/skills/versions/download.md)

    - [Get Skill Version](/docs/en/api/typescript/beta/skills/versions/retrieve.md)

    - [Delete Skill Version](/docs/en/api/typescript/beta/skills/versions/delete.md)

- [Webhooks](/docs/en/api/typescript/beta/webhooks.md)

  - [Unwrap](/docs/en/api/typescript/beta/webhooks/unwrap.md)

  - [Parse Unverified](/docs/en/api/typescript/beta/webhooks/parse_unverified.md)

- [User Profiles](/docs/en/api/typescript/beta/user_profiles.md)

  - [Create User Profile](/docs/en/api/typescript/beta/user_profiles/create.md)

  - [List User Profiles](/docs/en/api/typescript/beta/user_profiles/list.md)

  - [Get User Profile](/docs/en/api/typescript/beta/user_profiles/retrieve.md)

  - [Update User Profile](/docs/en/api/typescript/beta/user_profiles/update.md)

  - [Delete User Profile](/docs/en/api/typescript/beta/user_profiles/delete.md)

  - [Create Enrollment URL](/docs/en/api/typescript/beta/user_profiles/create_enrollment_url.md)

  - [Action URLs](/docs/en/api/typescript/beta/user_profiles/action_urls.md)

    - [Create Action URL](/docs/en/api/typescript/beta/user_profiles/action_urls/create.md)

  - [Eligibility Lists](/docs/en/api/typescript/beta/user_profiles/eligibility_lists.md)

    - [List Eligibility Lists](/docs/en/api/typescript/beta/user_profiles/eligibility_lists/list.md)

    - [Get Eligibility List](/docs/en/api/typescript/beta/user_profiles/eligibility_lists/retrieve.md)

    - [Download Eligibility List](/docs/en/api/typescript/beta/user_profiles/eligibility_lists/download.md)

  - [Providers](/docs/en/api/typescript/beta/user_profiles/providers.md)

    - [Google](/docs/en/api/typescript/beta/user_profiles/providers/google.md)

      - [Data Controls](/docs/en/api/typescript/beta/user_profiles/providers/google/data_controls.md)

        - [Get Google-Managed Data Controls](/docs/en/api/typescript/beta/user_profiles/providers/google/data_controls/retrieve.md)

        - [Update Google-Managed Data Controls](/docs/en/api/typescript/beta/user_profiles/providers/google/data_controls/update.md)

- [Dreams](/docs/en/api/typescript/beta/dreams.md)

  - [Create a Dream](/docs/en/api/typescript/beta/dreams/create.md)

  - [List Dreams](/docs/en/api/typescript/beta/dreams/list.md)

  - [Get a Dream](/docs/en/api/typescript/beta/dreams/retrieve.md)

  - [Cancel a Dream](/docs/en/api/typescript/beta/dreams/cancel.md)

  - [Archive a Dream](/docs/en/api/typescript/beta/dreams/archive.md)

- [Tunnels](/docs/en/api/typescript/beta/tunnels.md)

  - [Create Tunnel](/docs/en/api/typescript/beta/tunnels/create.md)

  - [Get Tunnel](/docs/en/api/typescript/beta/tunnels/retrieve.md)

  - [List Tunnels](/docs/en/api/typescript/beta/tunnels/list.md)

  - [Archive Tunnel](/docs/en/api/typescript/beta/tunnels/archive.md)

  - [Reveal Tunnel Token](/docs/en/api/typescript/beta/tunnels/reveal_token.md)

  - [Rotate Tunnel Token](/docs/en/api/typescript/beta/tunnels/rotate_token.md)

  - [Certificates](/docs/en/api/typescript/beta/tunnels/certificates.md)

    - [Create Tunnel Certificate](/docs/en/api/typescript/beta/tunnels/certificates/create.md)

    - [Get Tunnel Certificate](/docs/en/api/typescript/beta/tunnels/certificates/retrieve.md)

    - [List Tunnel Certificates](/docs/en/api/typescript/beta/tunnels/certificates/list.md)

    - [Archive Tunnel Certificate](/docs/en/api/typescript/beta/tunnels/certificates/archive.md)

- [Compliance](/docs/en/api/typescript/beta/compliance.md)

  - [Review](/docs/en/api/typescript/beta/compliance/review.md)

    - [Cases](/docs/en/api/typescript/beta/compliance/review/cases.md)

      - [List Review Cases](/docs/en/api/typescript/beta/compliance/review/cases/list.md)

      - [Get Review Case](/docs/en/api/typescript/beta/compliance/review/cases/retrieve.md)

      - [Respond to Review Case](/docs/en/api/typescript/beta/compliance/review/cases/respond.md)

    - [Notices](/docs/en/api/typescript/beta/compliance/review/notices.md)

      - [List Review Notices](/docs/en/api/typescript/beta/compliance/review/notices/list.md)

    - [Items](/docs/en/api/typescript/beta/compliance/review/items.md)

      - [Get Review Item](/docs/en/api/typescript/beta/compliance/review/items/retrieve.md)

- [Organization](/docs/en/api/typescript/beta/organization.md)

  - [Get Current Organization](/docs/en/api/typescript/beta/organization/retrieve.md)

  - [API Keys](/docs/en/api/typescript/beta/organization/api_keys.md)

    - [List API Keys](/docs/en/api/typescript/beta/organization/api_keys/list.md)

    - [Retrieve API Key (Admin API)](/docs/en/api/typescript/beta/organization/api_keys/retrieve.md)

    - [Update API Key](/docs/en/api/typescript/beta/organization/api_keys/update.md)

  - [External Keys](/docs/en/api/typescript/beta/organization/external_keys.md)

    - [Create External Key](/docs/en/api/typescript/beta/organization/external_keys/create.md)

    - [List External Keys](/docs/en/api/typescript/beta/organization/external_keys/list.md)

    - [Get External Key](/docs/en/api/typescript/beta/organization/external_keys/retrieve.md)

    - [Update External Key](/docs/en/api/typescript/beta/organization/external_keys/update.md)

    - [Delete External Key](/docs/en/api/typescript/beta/organization/external_keys/delete.md)

    - [Validate External Key](/docs/en/api/typescript/beta/organization/external_keys/validate.md)

  - [Federation](/docs/en/api/typescript/beta/organization/federation.md)

    - [Issuers](/docs/en/api/typescript/beta/organization/federation/issuers.md)

      - [Create Federation Issuer](/docs/en/api/typescript/beta/organization/federation/issuers/create.md)

      - [List Federation Issuers](/docs/en/api/typescript/beta/organization/federation/issuers/list.md)

      - [Get Federation Issuer](/docs/en/api/typescript/beta/organization/federation/issuers/retrieve.md)

      - [Update Federation Issuer](/docs/en/api/typescript/beta/organization/federation/issuers/update.md)

      - [Archive Federation Issuer](/docs/en/api/typescript/beta/organization/federation/issuers/archive.md)

    - [Rules](/docs/en/api/typescript/beta/organization/federation/rules.md)

      - [Create Federation Rule](/docs/en/api/typescript/beta/organization/federation/rules/create.md)

      - [List Federation Rules](/docs/en/api/typescript/beta/organization/federation/rules/list.md)

      - [Get Federation Rule](/docs/en/api/typescript/beta/organization/federation/rules/retrieve.md)

      - [Update Federation Rule](/docs/en/api/typescript/beta/organization/federation/rules/update.md)

      - [Archive Federation Rule](/docs/en/api/typescript/beta/organization/federation/rules/archive.md)

      - [Workspaces](/docs/en/api/typescript/beta/organization/federation/rules/workspaces.md)

        - [Add Federation Rule Workspace](/docs/en/api/typescript/beta/organization/federation/rules/workspaces/add.md)

        - [List Federation Rule Workspaces](/docs/en/api/typescript/beta/organization/federation/rules/workspaces/list.md)

        - [Remove Federation Rule Workspace](/docs/en/api/typescript/beta/organization/federation/rules/workspaces/remove.md)

  - [Invites](/docs/en/api/typescript/beta/organization/invites.md)

    - [Create Invite](/docs/en/api/typescript/beta/organization/invites/create.md)

    - [List Invites](/docs/en/api/typescript/beta/organization/invites/list.md)

    - [Get Invite](/docs/en/api/typescript/beta/organization/invites/retrieve.md)

    - [Delete Invite](/docs/en/api/typescript/beta/organization/invites/delete.md)

  - [Service Accounts](/docs/en/api/typescript/beta/organization/service_accounts.md)

    - [Create Service Account](/docs/en/api/typescript/beta/organization/service_accounts/create.md)

    - [List Service Accounts](/docs/en/api/typescript/beta/organization/service_accounts/list.md)

    - [Get Service Account](/docs/en/api/typescript/beta/organization/service_accounts/retrieve.md)

    - [Update Service Account](/docs/en/api/typescript/beta/organization/service_accounts/update.md)

    - [Archive Service Account](/docs/en/api/typescript/beta/organization/service_accounts/archive.md)

    - [Workspaces](/docs/en/api/typescript/beta/organization/service_accounts/workspaces.md)

      - [Add Workspace To Service Account](/docs/en/api/typescript/beta/organization/service_accounts/workspaces/add.md)

      - [List Workspaces For Service Account](/docs/en/api/typescript/beta/organization/service_accounts/workspaces/list.md)

      - [Remove Workspace From Service Account](/docs/en/api/typescript/beta/organization/service_accounts/workspaces/remove.md)

  - [External Storage](/docs/en/api/typescript/beta/organization/external_storage.md)

    - [Create External Storage](/docs/en/api/typescript/beta/organization/external_storage/create.md)

    - [List External Storage](/docs/en/api/typescript/beta/organization/external_storage/list.md)

    - [Get External Storage](/docs/en/api/typescript/beta/organization/external_storage/retrieve.md)

    - [Update External Storage](/docs/en/api/typescript/beta/organization/external_storage/update.md)

    - [Delete External Storage](/docs/en/api/typescript/beta/organization/external_storage/delete.md)

    - [Activate External Storage](/docs/en/api/typescript/beta/organization/external_storage/activate.md)

  - [Providers](/docs/en/api/typescript/beta/organization/providers.md)

    - [Google](/docs/en/api/typescript/beta/organization/providers/google.md)

      - [Projects](/docs/en/api/typescript/beta/organization/providers/google/projects.md)

        - [Data Controls](/docs/en/api/typescript/beta/organization/providers/google/projects/data_controls.md)

          - [Get Google-Managed Project Data Controls](/docs/en/api/typescript/beta/organization/providers/google/projects/data_controls/retrieve.md)

          - [Update Google-Managed Project Data Controls](/docs/en/api/typescript/beta/organization/providers/google/projects/data_controls/update.md)

  - [Users](/docs/en/api/typescript/beta/organization/users.md)

    - [List Users](/docs/en/api/typescript/beta/organization/users/list.md)

    - [Get User](/docs/en/api/typescript/beta/organization/users/retrieve.md)

    - [Update User](/docs/en/api/typescript/beta/organization/users/update.md)

    - [Remove User](/docs/en/api/typescript/beta/organization/users/remove.md)

    - [Sign Out User](/docs/en/api/typescript/beta/organization/users/sign_out.md)

  - [Workspaces](/docs/en/api/typescript/beta/organization/workspaces.md)

    - [List Workspaces](/docs/en/api/typescript/beta/organization/workspaces/list.md)

    - [Create Workspace](/docs/en/api/typescript/beta/organization/workspaces/create.md)

    - [Get Workspace](/docs/en/api/typescript/beta/organization/workspaces/retrieve.md)

    - [Update Workspace](/docs/en/api/typescript/beta/organization/workspaces/update.md)

    - [Archive Workspace](/docs/en/api/typescript/beta/organization/workspaces/archive.md)

    - [Rate Limits](/docs/en/api/typescript/beta/organization/workspaces/rate_limits.md)

      - [List Workspace Rate Limits](/docs/en/api/typescript/beta/organization/workspaces/rate_limits/list.md)

      - [Set Workspace Rate Limits](/docs/en/api/typescript/beta/organization/workspaces/rate_limits/update.md)

    - [Members](/docs/en/api/typescript/beta/organization/workspaces/members.md)

      - [List Workspace Members](/docs/en/api/typescript/beta/organization/workspaces/members/list.md)

      - [Create Workspace Member](/docs/en/api/typescript/beta/organization/workspaces/members/add.md)

      - [Get Workspace Member](/docs/en/api/typescript/beta/organization/workspaces/members/retrieve.md)

      - [Update Workspace Member](/docs/en/api/typescript/beta/organization/workspaces/members/update.md)

      - [Delete Workspace Member](/docs/en/api/typescript/beta/organization/workspaces/members/remove.md)

    - [Service Accounts](/docs/en/api/typescript/beta/organization/workspaces/service_accounts.md)

      - [List Service Account Workspace Members](/docs/en/api/typescript/beta/organization/workspaces/service_accounts/list.md)

      - [Create Service Account Workspace Member](/docs/en/api/typescript/beta/organization/workspaces/service_accounts/add.md)

      - [Get Service Account Workspace Member](/docs/en/api/typescript/beta/organization/workspaces/service_accounts/retrieve.md)

      - [Update Service Account Workspace Member](/docs/en/api/typescript/beta/organization/workspaces/service_accounts/update.md)

      - [Delete Service Account Workspace Member](/docs/en/api/typescript/beta/organization/workspaces/service_accounts/remove.md)

  - [Rate Limits](/docs/en/api/typescript/beta/organization/rate_limits.md)

    - [List Organization Rate Limits](/docs/en/api/typescript/beta/organization/rate_limits/list.md)

  - [Compliance Settings](/docs/en/api/typescript/beta/organization/compliance_settings.md)

    - [Get Compliance Settings](/docs/en/api/typescript/beta/organization/compliance_settings/retrieve.md)

    - [Update Compliance Settings](/docs/en/api/typescript/beta/organization/compliance_settings/update.md)

  - [IP Allowlist](/docs/en/api/typescript/beta/organization/ip_allowlist.md)

    - [Get IP Allowlist](/docs/en/api/typescript/beta/organization/ip_allowlist/retrieve.md)

    - [Replace IP Allowlist](/docs/en/api/typescript/beta/organization/ip_allowlist/update.md)

  - [Analytics](/docs/en/api/typescript/beta/organization/analytics.md)

    - [Summaries](/docs/en/api/typescript/beta/organization/analytics/summaries.md)

      - [Get Activity Summaries](/docs/en/api/typescript/beta/organization/analytics/summaries/list.md)

    - [Users](/docs/en/api/typescript/beta/organization/analytics/users.md)

      - [List User Activity](/docs/en/api/typescript/beta/organization/analytics/users/list.md)

    - [Apps](/docs/en/api/typescript/beta/organization/analytics/apps.md)

      - [Chat](/docs/en/api/typescript/beta/organization/analytics/apps/chat.md)

        - [Projects](/docs/en/api/typescript/beta/organization/analytics/apps/chat/projects.md)

          - [Get Chat Project Usage](/docs/en/api/typescript/beta/organization/analytics/apps/chat/projects/list.md)

    - [Projects](/docs/en/api/typescript/beta/organization/analytics/projects.md)

      - [Get Project Usage](/docs/en/api/typescript/beta/organization/analytics/projects/list.md)

    - [Connectors](/docs/en/api/typescript/beta/organization/analytics/connectors.md)

      - [Get Connector Usage](/docs/en/api/typescript/beta/organization/analytics/connectors/list.md)

    - [Plugins](/docs/en/api/typescript/beta/organization/analytics/plugins.md)

      - [Get Plugin Usage](/docs/en/api/typescript/beta/organization/analytics/plugins/list.md)

    - [Skills](/docs/en/api/typescript/beta/organization/analytics/skills.md)

      - [Get Skill Usage](/docs/en/api/typescript/beta/organization/analytics/skills/list.md)

    - [Artifacts](/docs/en/api/typescript/beta/organization/analytics/artifacts.md)

      - [Get Artifact Activity](/docs/en/api/typescript/beta/organization/analytics/artifacts/list.md)

    - [Usage](/docs/en/api/typescript/beta/organization/analytics/usage.md)

      - [Get Token Usage By Dimension](/docs/en/api/typescript/beta/organization/analytics/usage/list.md)

    - [Cost](/docs/en/api/typescript/beta/organization/analytics/cost.md)

      - [Get Cost By Dimension](/docs/en/api/typescript/beta/organization/analytics/cost/list.md)

    - [Usage Report](/docs/en/api/typescript/beta/organization/analytics/usage_report.md)

      - [Get Token Usage Over Time](/docs/en/api/typescript/beta/organization/analytics/usage_report/list.md)

    - [User Usage Report](/docs/en/api/typescript/beta/organization/analytics/user_usage_report.md)

      - [Get Per-User Token Usage](/docs/en/api/typescript/beta/organization/analytics/user_usage_report/list.md)

    - [Cost Report](/docs/en/api/typescript/beta/organization/analytics/cost_report.md)

      - [Get Cost Over Time](/docs/en/api/typescript/beta/organization/analytics/cost_report/list.md)

    - [User Cost Report](/docs/en/api/typescript/beta/organization/analytics/user_cost_report.md)

      - [Get Per-User Cost](/docs/en/api/typescript/beta/organization/analytics/user_cost_report/list.md)

  - [Spend Limits](/docs/en/api/typescript/beta/organization/spend_limits.md)

    - [Set Spend Limit](/docs/en/api/typescript/beta/organization/spend_limits/set.md)

    - [Get Spend Limit](/docs/en/api/typescript/beta/organization/spend_limits/retrieve.md)

    - [Delete Spend Limit](/docs/en/api/typescript/beta/organization/spend_limits/delete.md)

    - [List Spend Limits](/docs/en/api/typescript/beta/organization/spend_limits/list.md)

    - [Effective](/docs/en/api/typescript/beta/organization/spend_limits/effective.md)

      - [List Effective Spend Limits](/docs/en/api/typescript/beta/organization/spend_limits/effective/list.md)

    - [Increase Requests](/docs/en/api/typescript/beta/organization/spend_limits/increase_requests.md)

      - [List Spend Limit Increase Requests](/docs/en/api/typescript/beta/organization/spend_limits/increase_requests/list.md)

      - [Get Spend Limit Increase Request](/docs/en/api/typescript/beta/organization/spend_limits/increase_requests/retrieve.md)

      - [Approve Spend Limit Increase Request](/docs/en/api/typescript/beta/organization/spend_limits/increase_requests/approve.md)

      - [Deny Spend Limit Increase Request](/docs/en/api/typescript/beta/organization/spend_limits/increase_requests/deny.md)

  - [RBAC Groups](/docs/en/api/typescript/beta/organization/rbac_groups.md)

    - [Create RBAC Group](/docs/en/api/typescript/beta/organization/rbac_groups/create.md)

    - [List RBAC Groups](/docs/en/api/typescript/beta/organization/rbac_groups/list.md)

    - [Get RBAC Group](/docs/en/api/typescript/beta/organization/rbac_groups/retrieve.md)

    - [Update RBAC Group](/docs/en/api/typescript/beta/organization/rbac_groups/update.md)

    - [Delete RBAC Group](/docs/en/api/typescript/beta/organization/rbac_groups/delete.md)

    - [Members](/docs/en/api/typescript/beta/organization/rbac_groups/members.md)

      - [List RBAC Group Members](/docs/en/api/typescript/beta/organization/rbac_groups/members/list.md)

      - [Add RBAC Group Member](/docs/en/api/typescript/beta/organization/rbac_groups/members/add.md)

      - [Remove RBAC Group Member](/docs/en/api/typescript/beta/organization/rbac_groups/members/remove.md)

  - [RBAC Roles](/docs/en/api/typescript/beta/organization/rbac_roles.md)

    - [List RBAC Roles](/docs/en/api/typescript/beta/organization/rbac_roles/list.md)

    - [Get RBAC Role](/docs/en/api/typescript/beta/organization/rbac_roles/retrieve.md)

    - [Permissions](/docs/en/api/typescript/beta/organization/rbac_roles/permissions.md)

      - [List RBAC Role Permissions](/docs/en/api/typescript/beta/organization/rbac_roles/permissions/list.md)

  - [Plugins](/docs/en/api/typescript/beta/organization/plugins.md)

    - [Create Plugin](/docs/en/api/typescript/beta/organization/plugins/create.md)

    - [Get Plugin](/docs/en/api/typescript/beta/organization/plugins/retrieve.md)

    - [Update Plugin](/docs/en/api/typescript/beta/organization/plugins/update.md)

    - [List Plugins](/docs/en/api/typescript/beta/organization/plugins/list.md)

    - [Delete Plugin](/docs/en/api/typescript/beta/organization/plugins/delete.md)

    - [Versions](/docs/en/api/typescript/beta/organization/plugins/versions.md)

      - [Create Plugin Version](/docs/en/api/typescript/beta/organization/plugins/versions/create.md)

      - [List Plugin Versions](/docs/en/api/typescript/beta/organization/plugins/versions/list.md)

      - [Get Plugin Version](/docs/en/api/typescript/beta/organization/plugins/versions/retrieve.md)

      - [Download Plugin Version Archive](/docs/en/api/typescript/beta/organization/plugins/versions/download.md)

    - [Installation Settings](/docs/en/api/typescript/beta/organization/plugins/installation_settings.md)

      - [List Plugin Installation Settings](/docs/en/api/typescript/beta/organization/plugins/installation_settings/list.md)

      - [Set Plugin Installation Setting](/docs/en/api/typescript/beta/organization/plugins/installation_settings/update.md)

      - [Remove Plugin Installation Setting](/docs/en/api/typescript/beta/organization/plugins/installation_settings/remove.md)

    - [Shares](/docs/en/api/typescript/beta/organization/plugins/shares.md)

      - [List Plugin Shares](/docs/en/api/typescript/beta/organization/plugins/shares/list.md)

  - [Plugin Marketplaces](/docs/en/api/typescript/beta/organization/plugin_marketplaces.md)

    - [List Plugin Marketplaces](/docs/en/api/typescript/beta/organization/plugin_marketplaces/list.md)

    - [Get Plugin Marketplace](/docs/en/api/typescript/beta/organization/plugin_marketplaces/retrieve.md)

    - [Update Plugin Marketplace](/docs/en/api/typescript/beta/organization/plugin_marketplaces/update.md)

    - [Validate Plugin Marketplace Repository](/docs/en/api/typescript/beta/organization/plugin_marketplaces/validate_repository.md)

    - [Validate Plugin Marketplace Archive](/docs/en/api/typescript/beta/organization/plugin_marketplaces/validate_archive.md)

  - [Academy](/docs/en/api/typescript/beta/organization/academy.md)

    - [Enrollments](/docs/en/api/typescript/beta/organization/academy/enrollments.md)

      - [List Academy Enrollments](/docs/en/api/typescript/beta/organization/academy/enrollments/list.md)

  - [Connectors](/docs/en/api/typescript/beta/organization/connectors.md)

    - [List Connectors](/docs/en/api/typescript/beta/organization/connectors/list.md)

    - [Get Connector](/docs/en/api/typescript/beta/organization/connectors/retrieve.md)

    - [RBAC Roles](/docs/en/api/typescript/beta/organization/connectors/rbac_roles.md)

      - [List Connector RBAC Roles](/docs/en/api/typescript/beta/organization/connectors/rbac_roles/list.md)

  - [Connector Requests](/docs/en/api/typescript/beta/organization/connector_requests.md)

    - [List Connector Requests](/docs/en/api/typescript/beta/organization/connector_requests/list.md)

    - [Get Connector Request](/docs/en/api/typescript/beta/organization/connector_requests/retrieve.md)

    - [Approve Connector Request](/docs/en/api/typescript/beta/organization/connector_requests/approve.md)

    - [Deny Connector Request](/docs/en/api/typescript/beta/organization/connector_requests/deny.md)

    - [Requesters](/docs/en/api/typescript/beta/organization/connector_requests/requesters.md)

      - [List Connector Request Requesters](/docs/en/api/typescript/beta/organization/connector_requests/requesters/list.md)

  - [Connector Request Blocks](/docs/en/api/typescript/beta/organization/connector_request_blocks.md)

    - [List Connector Request Blocks](/docs/en/api/typescript/beta/organization/connector_request_blocks/list.md)

    - [Get Connector Request Block](/docs/en/api/typescript/beta/organization/connector_request_blocks/retrieve.md)

    - [Set Connector Request Block](/docs/en/api/typescript/beta/organization/connector_request_blocks/set.md)

    - [Delete Connector Request Block](/docs/en/api/typescript/beta/organization/connector_request_blocks/delete.md)

  - [Telemetry Destinations](/docs/en/api/typescript/beta/organization/telemetry_destinations.md)

    - [Create a Telemetry Destination](/docs/en/api/typescript/beta/organization/telemetry_destinations/create.md)

    - [List Telemetry Destinations](/docs/en/api/typescript/beta/organization/telemetry_destinations/list.md)

    - [Retrieve a Telemetry Destination](/docs/en/api/typescript/beta/organization/telemetry_destinations/retrieve.md)

    - [Update a Telemetry Destination](/docs/en/api/typescript/beta/organization/telemetry_destinations/update.md)

    - [Delete a Telemetry Destination](/docs/en/api/typescript/beta/organization/telemetry_destinations/delete.md)

    - [Test a Telemetry Destination](/docs/en/api/typescript/beta/organization/telemetry_destinations/test.md)

    - [Workspaces](/docs/en/api/typescript/beta/organization/telemetry_destinations/workspaces.md)

      - [List Telemetry Destination Workspaces](/docs/en/api/typescript/beta/organization/telemetry_destinations/workspaces/list.md)

      - [Add a Telemetry Destination Workspace](/docs/en/api/typescript/beta/organization/telemetry_destinations/workspaces/add.md)

      - [Remove a Telemetry Destination Workspace](/docs/en/api/typescript/beta/organization/telemetry_destinations/workspaces/remove.md)

  - [Webhooks](/docs/en/api/typescript/beta/organization/webhooks.md)

    - [Create Organization Webhook Endpoint](/docs/en/api/typescript/beta/organization/webhooks/create.md)

    - [List Organization Webhook Endpoints](/docs/en/api/typescript/beta/organization/webhooks/list.md)

    - [Get Organization Webhook Endpoint](/docs/en/api/typescript/beta/organization/webhooks/retrieve.md)

    - [Update Organization Webhook Endpoint](/docs/en/api/typescript/beta/organization/webhooks/update.md)

    - [Delete Organization Webhook Endpoint](/docs/en/api/typescript/beta/organization/webhooks/delete.md)

    - [Regenerate Organization Webhook Endpoint Signing Secret](/docs/en/api/typescript/beta/organization/webhooks/regenerate_signing_secret.md)

  - [Apps](/docs/en/api/typescript/beta/organization/apps.md)

    - [Project Tag Keys](/docs/en/api/typescript/beta/organization/apps/project_tag_keys.md)

      - [List Project Tag Keys](/docs/en/api/typescript/beta/organization/apps/project_tag_keys/list.md)

      - [Get Project Tag Key](/docs/en/api/typescript/beta/organization/apps/project_tag_keys/retrieve.md)

      - [Values](/docs/en/api/typescript/beta/organization/apps/project_tag_keys/values.md)

        - [List Project Tag Values](/docs/en/api/typescript/beta/organization/apps/project_tag_keys/values/list.md)

        - [Add Project Tag Value](/docs/en/api/typescript/beta/organization/apps/project_tag_keys/values/create.md)

    - [Projects](/docs/en/api/typescript/beta/organization/apps/projects.md)

      - [Tags](/docs/en/api/typescript/beta/organization/apps/projects/tags.md)

        - [Get Project Tags](/docs/en/api/typescript/beta/organization/apps/projects/tags/retrieve.md)

        - [Update Project Tags](/docs/en/api/typescript/beta/organization/apps/projects/tags/update.md)

  - [Claude Code](/docs/en/api/typescript/beta/organization/claude_code.md)

    - [Managed Settings](/docs/en/api/typescript/beta/organization/claude_code/managed_settings.md)

      - [Configuration](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/configuration.md)

        - [Get Claude Code Managed Settings Configuration](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/configuration/retrieve.md)

        - [Update Claude Code Managed Settings Configuration](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/configuration/update.md)

      - [RBAC Groups](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/rbac_groups.md)

        - [List RBAC Group Claude Code Managed Settings](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/rbac_groups/list.md)

        - [Get RBAC Group Claude Code Managed Settings](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/rbac_groups/retrieve.md)

        - [Set RBAC Group Claude Code Managed Settings](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/rbac_groups/set.md)

        - [Delete RBAC Group Claude Code Managed Settings](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/rbac_groups/delete.md)

      - [RBAC Group Default](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/rbac_group_default.md)

        - [Get RBAC Group Default Claude Code Managed Settings](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/rbac_group_default/retrieve.md)

        - [Update RBAC Group Default Claude Code Managed Settings](/docs/en/api/typescript/beta/organization/claude_code/managed_settings/rbac_group_default/update.md)

  - [Claude Tag](/docs/en/api/typescript/beta/organization/claude_tag.md)

    - [Slack Channels](/docs/en/api/typescript/beta/organization/claude_tag/slack_channels.md)

      - [Set Up Slack Channel](/docs/en/api/typescript/beta/organization/claude_tag/slack_channels/create.md)

      - [List Slack Channels](/docs/en/api/typescript/beta/organization/claude_tag/slack_channels/list.md)

      - [Get Slack Channel](/docs/en/api/typescript/beta/organization/claude_tag/slack_channels/retrieve.md)

      - [Update Slack Channel](/docs/en/api/typescript/beta/organization/claude_tag/slack_channels/update.md)

      - [Remove Slack Channel](/docs/en/api/typescript/beta/organization/claude_tag/slack_channels/delete.md)

    - [Slack Workspaces](/docs/en/api/typescript/beta/organization/claude_tag/slack_workspaces.md)

      - [List Slack Workspaces](/docs/en/api/typescript/beta/organization/claude_tag/slack_workspaces/list.md)

      - [Get Slack Workspace](/docs/en/api/typescript/beta/organization/claude_tag/slack_workspaces/retrieve.md)

      - [Update Slack Workspace](/docs/en/api/typescript/beta/organization/claude_tag/slack_workspaces/update.md)

    - [Bundles](/docs/en/api/typescript/beta/organization/claude_tag/bundles.md)

      - [List Bundles](/docs/en/api/typescript/beta/organization/claude_tag/bundles/list.md)

      - [Create Bundle](/docs/en/api/typescript/beta/organization/claude_tag/bundles/create.md)

      - [Get Bundle](/docs/en/api/typescript/beta/organization/claude_tag/bundles/retrieve.md)

      - [Update Bundle](/docs/en/api/typescript/beta/organization/claude_tag/bundles/update.md)

      - [Plugins](/docs/en/api/typescript/beta/organization/claude_tag/bundles/plugins.md)

        - [Get Bundle Plugins](/docs/en/api/typescript/beta/organization/claude_tag/bundles/plugins/retrieve.md)

        - [Update Bundle Plugins](/docs/en/api/typescript/beta/organization/claude_tag/bundles/plugins/update.md)

      - [Repositories](/docs/en/api/typescript/beta/organization/claude_tag/bundles/repositories.md)

        - [Get Bundle Repositories](/docs/en/api/typescript/beta/organization/claude_tag/bundles/repositories/retrieve.md)

        - [Update Bundle Repositories](/docs/en/api/typescript/beta/organization/claude_tag/bundles/repositories/update.md)

      - [Credentials](/docs/en/api/typescript/beta/organization/claude_tag/bundles/credentials.md)

        - [List Bundle Credentials](/docs/en/api/typescript/beta/organization/claude_tag/bundles/credentials/list.md)

        - [Create Bundle Credential](/docs/en/api/typescript/beta/organization/claude_tag/bundles/credentials/create.md)

        - [Get Bundle Credential](/docs/en/api/typescript/beta/organization/claude_tag/bundles/credentials/retrieve.md)

        - [Update Bundle Credential](/docs/en/api/typescript/beta/organization/claude_tag/bundles/credentials/update.md)

        - [Delete Bundle Credential](/docs/en/api/typescript/beta/organization/claude_tag/bundles/credentials/delete.md)

      - [Domains](/docs/en/api/typescript/beta/organization/claude_tag/bundles/domains.md)

        - [List Bundle Domains](/docs/en/api/typescript/beta/organization/claude_tag/bundles/domains/list.md)

        - [Create Bundle Domain](/docs/en/api/typescript/beta/organization/claude_tag/bundles/domains/create.md)

        - [Get Bundle Domain](/docs/en/api/typescript/beta/organization/claude_tag/bundles/domains/retrieve.md)

        - [Update Bundle Domain](/docs/en/api/typescript/beta/organization/claude_tag/bundles/domains/update.md)

        - [Delete Bundle Domain](/docs/en/api/typescript/beta/organization/claude_tag/bundles/domains/delete.md)

      - [Targets](/docs/en/api/typescript/beta/organization/claude_tag/bundles/targets.md)

        - [List Bundle Targets](/docs/en/api/typescript/beta/organization/claude_tag/bundles/targets/list.md)

        - [Attach Bundle](/docs/en/api/typescript/beta/organization/claude_tag/bundles/targets/create.md)

        - [Get Bundle Target](/docs/en/api/typescript/beta/organization/claude_tag/bundles/targets/retrieve.md)

        - [Detach Bundle](/docs/en/api/typescript/beta/organization/claude_tag/bundles/targets/delete.md)

- [Bedrock](/docs/en/api/typescript/beta/bedrock.md)

  - [Agents](/docs/en/api/typescript/beta/bedrock/agents.md)

    - [Create Agent](/docs/en/api/typescript/beta/bedrock/agents/create.md)

    - [List Agents](/docs/en/api/typescript/beta/bedrock/agents/list.md)

    - [Get Agent](/docs/en/api/typescript/beta/bedrock/agents/retrieve.md)

    - [Update Agent](/docs/en/api/typescript/beta/bedrock/agents/update.md)

    - [Archive Agent](/docs/en/api/typescript/beta/bedrock/agents/archive.md)

    - [Versions](/docs/en/api/typescript/beta/bedrock/agents/versions.md)

      - [List Agent Versions](/docs/en/api/typescript/beta/bedrock/agents/versions/list.md)

  - [Sessions](/docs/en/api/typescript/beta/bedrock/sessions.md)

    - [Create Session](/docs/en/api/typescript/beta/bedrock/sessions/create.md)

    - [List Sessions](/docs/en/api/typescript/beta/bedrock/sessions/list.md)

    - [Get Session](/docs/en/api/typescript/beta/bedrock/sessions/retrieve.md)

    - [Update Session](/docs/en/api/typescript/beta/bedrock/sessions/update.md)

    - [Delete Session](/docs/en/api/typescript/beta/bedrock/sessions/delete.md)

    - [Archive Session](/docs/en/api/typescript/beta/bedrock/sessions/archive.md)

    - [Events](/docs/en/api/typescript/beta/bedrock/sessions/events.md)

      - [List Events](/docs/en/api/typescript/beta/bedrock/sessions/events/list.md)

      - [Send Events](/docs/en/api/typescript/beta/bedrock/sessions/events/send.md)

      - [Stream Events](/docs/en/api/typescript/beta/bedrock/sessions/events/stream.md)

    - [Threads](/docs/en/api/typescript/beta/bedrock/sessions/threads.md)

      - [List Session Threads](/docs/en/api/typescript/beta/bedrock/sessions/threads/list.md)

      - [Get Session Thread](/docs/en/api/typescript/beta/bedrock/sessions/threads/retrieve.md)

      - [Archive Session Thread](/docs/en/api/typescript/beta/bedrock/sessions/threads/archive.md)

      - [Events](/docs/en/api/typescript/beta/bedrock/sessions/threads/events.md)

        - [List Session Thread Events](/docs/en/api/typescript/beta/bedrock/sessions/threads/events/list.md)

        - [Stream Session Thread Events](/docs/en/api/typescript/beta/bedrock/sessions/threads/events/stream.md)

  - [Memory Stores](/docs/en/api/typescript/beta/bedrock/memory_stores.md)

    - [Create a Memory Store](/docs/en/api/typescript/beta/bedrock/memory_stores/create.md)

    - [List Memory Stores](/docs/en/api/typescript/beta/bedrock/memory_stores/list.md)

    - [Retrieve a Memory Store](/docs/en/api/typescript/beta/bedrock/memory_stores/retrieve.md)

    - [Update a Memory Store](/docs/en/api/typescript/beta/bedrock/memory_stores/update.md)

    - [Delete a Memory Store](/docs/en/api/typescript/beta/bedrock/memory_stores/delete.md)

    - [Archive a Memory Store](/docs/en/api/typescript/beta/bedrock/memory_stores/archive.md)

    - [Memories](/docs/en/api/typescript/beta/bedrock/memory_stores/memories.md)

      - [Create a Memory](/docs/en/api/typescript/beta/bedrock/memory_stores/memories/create.md)

      - [List Memories](/docs/en/api/typescript/beta/bedrock/memory_stores/memories/list.md)

      - [Retrieve a Memory](/docs/en/api/typescript/beta/bedrock/memory_stores/memories/retrieve.md)

      - [Update a Memory](/docs/en/api/typescript/beta/bedrock/memory_stores/memories/update.md)

      - [Delete a Memory](/docs/en/api/typescript/beta/bedrock/memory_stores/memories/delete.md)

    - [Memory Versions](/docs/en/api/typescript/beta/bedrock/memory_stores/memory_versions.md)

      - [List Memory Versions](/docs/en/api/typescript/beta/bedrock/memory_stores/memory_versions/list.md)

      - [Retrieve a Memory Version](/docs/en/api/typescript/beta/bedrock/memory_stores/memory_versions/retrieve.md)

      - [Redact a Memory Version](/docs/en/api/typescript/beta/bedrock/memory_stores/memory_versions/redact.md)

---

*Copyright © Anthropic. All rights reserved.*
