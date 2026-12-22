# <img src="https://images.mindcloud.co/apps/icons/pipedream_1776265444480.png" alt="Pipedream logo" width="28" height="28"> Pipedream: Universal API

Connect to Pipedream's REST API for workflows, apps, sources, and account data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pipedream/latest
- **Category:** IT Operations / Integration & Automation
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pipedream.com
- **Vendor API docs:** https://pipedream.com/docs/rest-api/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List apps](actions/list-apps.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Get a new access token](actions/get-a-new-access-token.md) | create | Creates a new OAuth access token in Pipedream. |
| [Revoke an access token](actions/revoke-an-access-token.md) | delete | Revokes an OAuth access token in Pipedream. |

### Applications

| Action | Operation | Description |
| --- | --- | --- |
| [Get an app](actions/get-an-app.md) | read | Retrieves details for an app from Pipedream. |
| [List apps](actions/list-apps.md) | read | Retrieves a list of apps from Pipedream. |

### Data Sources

| Action | Operation | Description |
| --- | --- | --- |
| [Create a source](actions/create-a-source.md) | create | Creates a new source in Pipedream. |
| [Delete a source](actions/delete-a-source.md) | delete | Deletes an existing source from Pipedream. |
| [Get workspaces's sources](actions/get-workspaces-sources.md) | read | Retrieves sources for a workspace from Pipedream. |
| [Update a source](actions/update-a-source.md) | update | Updates an existing source in Pipedream. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Delete source events](actions/delete-source-events.md) | delete | Deletes all events for a source in Pipedream. |
| [Get source events](actions/get-source-events.md) | read | Retrieves event summaries for a source in Pipedream. |
| [Get workflow emits](actions/get-workflows-emits.md) | read | Retrieves emitted event summaries for a workflow in Pipedream. |
| [Get workflow errors](actions/get-workflows-errors.md) | read | Retrieves error event summaries for a workflow in Pipedream. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Create a component](actions/create-a-component.md) | create | Creates a new component in Pipedream. |
| [Get a component](actions/get-a-component.md) | read | Retrieves a component from Pipedream by ID or key. |
| [Get a component from the global registry](actions/get-a-component-from-the-global-registry.md) | read | Retrieves a registry component from Pipedream by key. |
| [Search for registry components](actions/search-for-registry-components.md) | read | Finds registry components in Pipedream by natural-language query. |

### Subscriptions

| Action | Operation | Description |
| --- | --- | --- |
| [Automatically subscribe a listener to events from new workflows / sources](actions/auto-subscribe-listener-to-events.md) | create | Creates an auto-subscription for new workflow or source events in Pipedream. |
| [Delete a subscription](actions/delete-a-subscription.md) | delete | Deletes an existing subscription from Pipedream. |
| [Get workspaces's subscriptions](actions/get-workspaces-subscriptions.md) | read | Retrieves subscriptions for a workspace from Pipedream. |
| [Listen for events from another source or workflow](actions/listen-for-events-from-another-source-or-workflow.md) | create | Creates a subscription to source or workflow events in Pipedream. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get current user info](actions/get-current-user-info.md) | read | Retrieves the current user's details from Pipedream. |

### Webhook Endpoints

| Action | Operation | Description |
| --- | --- | --- |
| [Create a webhook](actions/create-a-webhook.md) | create | Creates a new webhook in Pipedream. |
| [Delete a webhook](actions/delete-a-webhook.md) | delete | Deletes an existing webhook from Pipedream. |

### Workflows

| Action | Operation | Description |
| --- | --- | --- |
| [Create a workflow](actions/create-a-workflow.md) | create | Creates a new workflow in Pipedream. |
| [Get a workflow's details](actions/get-a-workflows-details.md) | read | Retrieves details for a workflow from Pipedream. |
| [Invoke workflow](actions/invoke-workflow.md) | create | Invokes a workflow run in Pipedream. |
| [Update a workflow](actions/update-a-workflow.md) | update | Updates an existing workflow in Pipedream. |

### Workspaces

| Action | Operation | Description |
| --- | --- | --- |
| [Get a workspace](actions/get-a-workspace.md) | read | Retrieves details for a workspace from Pipedream. |

