# <img src="https://images.mindcloud.co/apps/icons/port-api-ai-icon_1775758600565.png" alt="Port API AI logo" width="28" height="28"> Port API AI: Universal API

Port API AI wraps the Port API for catalog, blueprints, entities, scorecards, actions, teams, users, audit, integrations, AI, memory, and organization workflows.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/portAPIAI/latest
- **Actions:** 147
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://port.io
- **Vendor API docs:** https://docs.port.io/api-reference/port-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Blueprints](actions/list-blueprints.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portAPIAI/actions/list-blueprints/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (147)

### Action Automation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Action Automation](actions/create-action-automation.md) | create | Creates an action automation in Port. |
| [Delete Action Automation](actions/delete-action-automation.md) | delete | Deletes an action automation from Port. |
| [Get Action Automation](actions/get-action-automation.md) | read | Retrieves an action automation from Port. |
| [List Action Automations](actions/list-action-automations.md) | read | Retrieves action automations from Port. |
| [Update Action Automation](actions/update-action-automation.md) | update | Updates an action automation in Port. |

### Action Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Permissions](actions/get-action-permissions.md) | read | Retrieves action permissions from Port. |
| [Update Action Permissions](actions/update-action-permissions.md) | update | Updates action permissions in Port. |

### Action Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Action Run](actions/get-action-run.md) | read | Retrieves an action run from Port. |
| [List Action Runs](actions/list-action-runs.md) | read | Retrieves action runs from Port. |
| [Update Action Run](actions/update-action-run.md) | update | Updates an action run in Port. |

### Action Run Approval

| Action | Operation | Description |
| --- | --- | --- |
| [Approve Action Run](actions/approve-action-run.md) | update | Approves an action run in Port. |

### Action Run Log

| Action | Operation | Description |
| --- | --- | --- |
| [Add Action Run Log](actions/add-action-run-log.md) | create | Creates an action run log in Port. |
| [Get Action Run Logs](actions/get-action-run-logs.md) | read | Retrieves action run logs from Port. |

### Aggregation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Aggregate Entities](actions/aggregate-entities.md) | read | Retrieves aggregated entities from Port. |
| [Aggregate Entities Over Time](actions/aggregate-entities-over-time.md) | read | Retrieves entity aggregates over time from Port. |

### Ai Invocation

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI Invocation](actions/get-ai-invocation.md) | read | Retrieves an AI invocation from Port. |
| [Invoke AI](actions/invoke-ai.md) | create | Creates a general-purpose AI interaction in Port. |

### Ai Invocation Quota

| Action | Operation | Description |
| --- | --- | --- |
| [Get AI Invocation Quota](actions/get-ai-invocation-quota.md) | read | Retrieves AI invocation quota usage from Port. |

### Approvals

| Action | Operation | Description |
| --- | --- | --- |
| [List Action Run Approvers](actions/list-action-run-approvers.md) | read | Retrieves action run approvers from Port. |

### Audit Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Audit Logs](actions/get-audit-logs.md) | read | Retrieves audit logs from Port. |

### Auto Discovery Invocation

| Action | Operation | Description |
| --- | --- | --- |
| [Create Auto Discovery Invocation](actions/create-auto-discovery-invocation.md) | create | Creates an auto-discovery invocation in Port. |
| [Get Latest Auto Discovery Invocation](actions/get-latest-auto-discovery-invocation.md) | read |  |

### Auto Discovery Review

| Action | Operation | Description |
| --- | --- | --- |
| [Review Auto Discovery Suggestions](actions/review-auto-discovery-suggestions.md) | update | Reviews auto-discovery suggestions in Port. |

### Auto Discovery Suggestion

| Action | Operation | Description |
| --- | --- | --- |
| [Get Auto Discovery Suggestions](actions/get-auto-discovery-suggestions.md) | read |  |
| [Update Auto Discovery Suggestion](actions/update-auto-discovery-suggestion.md) | update |  |

### Blueprint

| Action | Operation | Description |
| --- | --- | --- |
| [Create Blueprint](actions/create-blueprint.md) | create | Creates a blueprint in Port. |
| [Delete Blueprint](actions/delete-blueprint.md) | delete | Deletes a blueprint from Port. |
| [Get Blueprint](actions/get-blueprint.md) | read | Retrieves a blueprint from Port. |
| [List Blueprints](actions/list-blueprints.md) | read | Retrieves blueprints from Port. |
| [Update Blueprint](actions/update-blueprint.md) | update | Updates a blueprint in Port. |

### Blueprint Entity Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blueprint Entity Count](actions/get-blueprint-entity-count.md) | read | Retrieves a blueprint's entity count from Port. |

### Blueprint Mirror Property

| Action | Operation | Description |
| --- | --- | --- |
| [Rename Blueprint Mirror Property](actions/rename-blueprint-mirror-property.md) | update | Updates a blueprint mirror property name in Port. |

### Blueprint Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Blueprint Permissions](actions/get-blueprint-permissions.md) | read | Retrieves blueprint permissions from Port. |
| [Update Blueprint Permissions](actions/update-blueprint-permissions.md) | update | Updates blueprint permissions in Port. |

### Blueprint Property

| Action | Operation | Description |
| --- | --- | --- |
| [Rename Blueprint Property](actions/rename-blueprint-property.md) | update | Updates a blueprint property name in Port. |

### Blueprint Relation

| Action | Operation | Description |
| --- | --- | --- |
| [Rename Blueprint Relation](actions/rename-blueprint-relation.md) | update | Updates a blueprint relation name in Port. |

### Credential Rotation

| Action | Operation | Description |
| --- | --- | --- |
| [Rotate User Credentials](actions/rotate-user-credentials.md) | create | Creates rotated credentials for a user in Port. |

### Credential Set

| Action | Operation | Description |
| --- | --- | --- |
| [Create Credential Set](actions/create-credential-set.md) | create |  |
| [Delete Credential Set](actions/delete-credential-set.md) | delete | Deletes a credential set from Port. |
| [List Credential Sets](actions/list-credential-sets.md) | read | Retrieves credential sets from Port. |
| [Update Credential Set](actions/update-credential-set.md) | update | Updates a credential set in Port. |

### Entity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entity](actions/create-entity.md) | create | Creates an entity in Port. |
| [Create Multiple Entities](actions/create-multiple-entities.md) | create | Creates multiple entities in Port. |
| [Delete Entity](actions/delete-entity.md) | delete | Deletes an entity from Port. |
| [Delete Multiple Entities](actions/delete-multiple-entities.md) | delete | Deletes multiple entities from Port. |
| [Get Entity](actions/get-entity.md) | read | Retrieves an entity from Port. |
| [List Blueprint Entities](actions/list-blueprint-entities.md) | read | Retrieves entities from a Port blueprint. |
| [Update Entity](actions/update-entity.md) | update | Updates an entity in Port. |

### Entity Property History

| Action | Operation | Description |
| --- | --- | --- |
| [Get Entity Properties History](actions/get-entity-properties-history.md) | read | Retrieves entity property history from Port. |

### Integration

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Integration](actions/delete-integration.md) | delete | Deletes an integration from Port. |
| [Get Integration](actions/get-integration.md) | read | Retrieves an integration from Port. |
| [List Integrations](actions/list-integrations.md) | read | Retrieves integrations from Port. |
| [Update Integration](actions/update-integration.md) | update | Updates an integration in Port. |
| [Update Integration Config](actions/update-integration-config.md) | update | Updates integration configuration in Port. |

### Integration Log

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Logs](actions/get-integration-logs.md) | read | Retrieves integration logs from Port. |

### Integration Sync Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Sync Metadata](actions/get-integration-sync-metadata.md) | read | Retrieves integration sync metadata from Port. |

### Integration Sync Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Integration Sync Metrics](actions/get-integration-sync-metrics.md) | read | Retrieves integration sync metrics from Port. |

### Llm Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Create LLM Provider](actions/create-llm-provider.md) | create | Creates an LLM provider in Port. |
| [Delete LLM Provider](actions/delete-llm-provider.md) | delete | Deletes an LLM provider from Port. |
| [Get LLM Provider](actions/get-llm-provider.md) | read | Retrieves an LLM provider from Port. |
| [List LLM Providers](actions/list-llm-providers.md) | read | Retrieves LLM providers from Port. |
| [Update LLM Provider](actions/update-llm-provider.md) | update | Updates an LLM provider in Port. |

### Llm Provider Default

| Action | Operation | Description |
| --- | --- | --- |
| [Get Default LLM Provider](actions/get-default-llm-provider.md) | read | Retrieves the default LLM provider from Port. |
| [Update Default LLM Provider](actions/update-default-llm-provider.md) | update | Updates the default LLM provider in Port. |

### Mcp Server

| Action | Operation | Description |
| --- | --- | --- |
| [Disconnect MCP User Server](actions/disconnect-mcp-user-server.md) | delete | Disconnects an MCP user server from Port. |
| [Get MCP User Server](actions/get-mcp-user-server.md) | read | Retrieves an MCP user server from Port. |
| [List MCP User Servers](actions/list-mcp-user-servers.md) | read | Retrieves MCP user servers from Port. |

### Mcp Template

| Action | Operation | Description |
| --- | --- | --- |
| [List MCP Templates](actions/list-mcp-templates.md) | read | Retrieves MCP server templates from Port. |

### Mcp Tool

| Action | Operation | Description |
| --- | --- | --- |
| [List MCP Server Tools](actions/list-mcp-server-tools.md) | read | Retrieves MCP server tools from Port. |

### Mcp Tool Call

| Action | Operation | Description |
| --- | --- | --- |
| [Call MCP Server Tool](actions/call-mcp-server-tool.md) | create | Calls an MCP server tool in Port. |

### Memory Record

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Memory Records](actions/delete-memory-records.md) | delete |  |
| [List Memory Records](actions/list-memory-records.md) | read |  |

### Memory Settings

| Action | Operation | Description |
| --- | --- | --- |
| [Get Memory Settings](actions/get-memory-settings.md) | read | Retrieves memory settings from Port. |
| [Update Memory Settings](actions/update-memory-settings.md) | update | Updates memory settings in Port. |

### Migration

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Migration](actions/cancel-migration.md) | update | Cancels a migration in Port. |
| [Create Migration](actions/create-migration.md) | create | Creates a migration in Port. |
| [Get Migration](actions/get-migration.md) | read | Retrieves a migration from Port. |
| [List Migrations](actions/list-migrations.md) | read | Retrieves migrations from Port. |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read | Retrieves organization details from Port. |
| [Update Organization](actions/update-organization.md) | update | Updates organization details in Port. |

### Organization Secret

| Action | Operation | Description |
| --- | --- | --- |
| [Create Organization Secret](actions/create-organization-secret.md) | create | Creates an organization secret in Port. |
| [Delete Organization Secret](actions/delete-organization-secret.md) | delete | Deletes an organization secret from Port. |
| [Get Organization Secret](actions/get-organization-secret.md) | read | Retrieves organization secret metadata from Port. |
| [List Organization Secrets](actions/list-organization-secrets.md) | read | Retrieves organization secret metadata from Port. |
| [Update Organization Secret](actions/update-organization-secret.md) | update | Updates an organization secret in Port. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Page](actions/delete-page.md) | delete |  |
| [Get Page](actions/get-page.md) | read |  |
| [List Pages](actions/list-pages.md) | read |  |

### Page Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Get Page Permissions](actions/get-page-permissions.md) | read |  |
| [Update Page Permissions](actions/update-page-permissions.md) | update |  |

### Permission Simulation

| Action | Operation | Description |
| --- | --- | --- |
| [Simulate Blueprint Permissions](actions/simulate-blueprint-permissions.md) | read | Retrieves simulated blueprint permissions from Port. |

### Plugin

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Plugin](actions/delete-plugin.md) | delete | Deletes a plugin from Port. |
| [Get Plugin](actions/get-plugin.md) | read | Retrieves a plugin from Port. |
| [List Plugins](actions/list-plugins.md) | read | Retrieves plugins from Port. |
| [Update Plugin Metadata](actions/update-plugin-metadata.md) | update | Updates plugin metadata in Port. |

### Plugin Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Finalize Plugin Upload](actions/finalize-plugin-upload.md) | create | Finalizes a plugin upload in Port. |
| [Get Plugin Update Upload URL](actions/get-plugin-update-upload-url.md) | update | Retrieves a plugin update upload URL from Port. |
| [Get Plugin Upload URL](actions/get-plugin-upload-url.md) | create | Retrieves a plugin upload URL from Port. |

### Prompt

| Action | Operation | Description |
| --- | --- | --- |
| [Get Prompt](actions/get-prompt.md) | read | Retrieves a prompt from Port. |
| [List Prompts](actions/list-prompts.md) | read | Retrieves prompts from Port. |

### Scorecard

| Action | Operation | Description |
| --- | --- | --- |
| [Create Scorecard](actions/create-scorecard.md) | create | Creates a scorecard in Port. |
| [Delete Scorecard](actions/delete-scorecard.md) | delete | Deletes a scorecard from Port. |
| [Get Scorecard](actions/get-scorecard.md) | read | Retrieves a scorecard from Port. |
| [List Blueprint Scorecards](actions/list-blueprint-scorecards.md) | read | Retrieves scorecards for a Port blueprint. |
| [List Scorecards](actions/list-scorecards.md) | read | Retrieves scorecards from Port. |
| [Update Scorecard](actions/update-scorecard.md) | update | Updates a scorecard in Port. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Blueprint Entities](actions/search-blueprint-entities.md) | read | Finds entities in a Port blueprint. |
| [Search Entities](actions/search-entities.md) | read | Finds entities in Port. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a team in Port. |
| [Delete Team](actions/delete-team.md) | delete | Deletes a team from Port. |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Port. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Port. |
| [Update Team](actions/update-team.md) | update | Updates a team in Port. |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Delete AI Invocation Feedback](actions/delete-ai-invocation-feedback.md) | delete |  |
| [Delete Memory Users](actions/delete-memory-users.md) | delete |  |
| [Delete Page Widget](actions/delete-page-widget.md) | delete |  |
| [Get Integration Metadata](actions/get-integration-metadata.md) | read | Retrieves integration metadata from Port. |
| [Get MCP OAuth2 Session Token](actions/get-mcpo-auth2-session-token.md) | read |  |
| [Get Webhook Metadata](actions/get-webhook-metadata.md) | read | Retrieves webhook metadata from Port. |
| [Get Workflow Node](actions/get-workflow-node.md) | read | Retrieves a workflow node from Port. |
| [Handle MCP OAuth2 Callback](actions/handle-mcpo-auth2-callback.md) | create |  |
| [Start MCP OAuth2 Authentication](actions/start-mcpo-auth2-authentication.md) | create |  |
| [Submit AI Invocation Feedback](actions/submit-ai-invocation-feedback.md) | update |  |
| [Update Page Widget](actions/update-page-widget.md) | update |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Delete User](actions/delete-user.md) | delete | Deletes a user from Port. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Port. |
| [List Users](actions/list-users.md) | read | Retrieves users from Port. |
| [Update User](actions/update-user.md) | update | Updates a user in Port. |

### User Invitation

| Action | Operation | Description |
| --- | --- | --- |
| [Invite User](actions/invite-user.md) | create | Invites a user to Port. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Port. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Port. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Port. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Port. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a webhook in Port. |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create | Creates a workflow in Port. |
| [Delete Workflow](actions/delete-workflow.md) | delete | Deletes a workflow from Port. |
| [Get Workflow](actions/get-workflow.md) | read | Retrieves a workflow from Port. |
| [List Workflows](actions/list-workflows.md) | read | Retrieves workflows from Port. |
| [Update Workflow](actions/update-workflow.md) | update | Updates a workflow in Port. |

### Workflow Node Permission

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow Node Permissions](actions/create-workflow-node-permissions.md) | create |  |
| [Delete Workflow Node Permissions](actions/delete-workflow-node-permissions.md) | delete |  |
| [Get Workflow Node Permissions](actions/get-workflow-node-permissions.md) | read |  |
| [Update Workflow Node Permissions](actions/update-workflow-node-permissions.md) | update |  |

### Workflow Node Run

| Action | Operation | Description |
| --- | --- | --- |
| [Update Workflow Node Run](actions/update-workflow-node-run.md) | update | Updates a workflow node run in Port. |

### Workflow Run

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Run](actions/get-workflow-run.md) | read | Retrieves a workflow run from Port. |
| [List Workflow Runs](actions/list-workflow-runs.md) | read | Retrieves workflow runs from Port. |
| [Trigger Workflow Run](actions/trigger-workflow-run.md) | create | Creates a workflow run in Port. |

