# <img src="https://images.mindcloud.co/apps/icons/image-2843-vectorized_1777572012208.png" alt="MindCloud logo" width="28" height="28"> MindCloud: Universal API

Manage MindCloud workflows, runs, connections, members, roles, environments, API keys, usage, and Universal API metadata.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mindCloud/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 46
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://mindcloud.co
- **Vendor API docs:** https://mindcloud.co/docs/api/rest/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (46)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create |  |
| [List API Keys](actions/list-api-keys.md) | read |  |
| [Revoke API Key](actions/revoke-api-key.md) | delete |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [List Platform Companies](actions/list-platform-companies.md) | read |  |
| [Update Company](actions/update-company.md) | update |  |

### Connection

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Connection](actions/delete-connection.md) | delete |  |
| [Get Connection](actions/get-connection.md) | read |  |
| [List Connections](actions/list-connections.md) | read |  |
| [Test Connection](actions/test-connection.md) | read |  |

### Current User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

### Environment

| Action | Operation | Description |
| --- | --- | --- |
| [List Environments](actions/list-environments.md) | read |  |

### Membership

| Action | Operation | Description |
| --- | --- | --- |
| [Invite Members](actions/invite-members.md) | create |  |
| [List Members](actions/list-members.md) | read |  |
| [Remove Member](actions/remove-member.md) | delete |  |
| [Update Member Role](actions/update-member-role.md) | update |  |

### Role

| Action | Operation | Description |
| --- | --- | --- |
| [Create Role](actions/create-role.md) | create |  |
| [Delete Role](actions/delete-role.md) | delete |  |
| [Get Role](actions/get-role.md) | read |  |
| [List Roles](actions/list-roles.md) | read |  |
| [Update Role](actions/update-role.md) | update |  |

### Universal Action

| Action | Operation | Description |
| --- | --- | --- |
| [Get Universal Action](actions/get-universal-action.md) | read |  |
| [List Universal Actions](actions/list-universal-actions.md) | read |  |
| [Run Universal Action](actions/run-universal-action.md) | create |  |

### Universal App

| Action | Operation | Description |
| --- | --- | --- |
| [List Universal Apps](actions/list-universal-apps.md) | read |  |

### Usage Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Daily Usage](actions/get-daily-usage.md) | read |  |
| [Get Usage](actions/get-usage.md) | read |  |

### Workflow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Workflow](actions/create-workflow.md) | create |  |
| [Delete Workflow](actions/delete-workflow.md) | delete |  |
| [Duplicate Workflow](actions/duplicate-workflow.md) | create |  |
| [Get Workflow](actions/get-workflow.md) | read |  |
| [List Workflows](actions/list-workflows.md) | read |  |
| [Update Workflow](actions/update-workflow.md) | update |  |

### Workflow Run

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Run](actions/cancel-run.md) | update |  |
| [Get Run](actions/get-run.md) | read |  |
| [List Workflow Runs](actions/list-workflow-runs.md) | read |  |
| [Run Workflow](actions/run-workflow.md) | create |  |

### Workflow Run Operation

| Action | Operation | Description |
| --- | --- | --- |
| [List Run Operations](actions/list-run-operations.md) | read |  |

### Workflow Run Step

| Action | Operation | Description |
| --- | --- | --- |
| [Get Run Step](actions/get-run-step.md) | read |  |
| [List Run Steps](actions/list-run-steps.md) | read |  |

### Workflow Runs

| Action | Operation | Description |
| --- | --- | --- |
| [List All Runs](actions/list-all-runs.md) | read |  |
| [List Failed Runs](actions/list-failed-runs.md) | read |  |
| [List Hourly Workflow Activity](actions/list-hourly-workflow-activity.md) | read |  |
| [List Workflow Activity](actions/list-workflow-activity.md) | read |  |

### Workflow Step

| Action | Operation | Description |
| --- | --- | --- |
| [Get Step Schema](actions/get-step-schema.md) | read |  |

### Workflow Usage Metric

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workflow Usage](actions/get-workflow-usage.md) | read |  |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [List All Workflow Steps](actions/list-all-workflow-steps.md) | read |  |

