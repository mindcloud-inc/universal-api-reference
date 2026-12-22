# <img src="https://images.mindcloud.co/apps/icons/google-dialogflow_1776347916477.png" alt="Google Dialogflow logo" width="28" height="28"> Google Dialogflow: Universal API

Build and manage Google Dialogflow CX conversational agents, flows, intents, entity types, pages, and webhooks through the Dialogflow API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/googleDialogflow/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://cloud.google.com/dialogflow
- **Vendor API docs:** https://docs.cloud.google.com/dialogflow/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Locations](actions/list-locations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleDialogflow/actions/list-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "projects/my-project"
  },
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates a new agent in Google Dialogflow. |
| [Delete Agent](actions/delete-agent.md) | delete | Deletes an existing agent from Google Dialogflow. |
| [Export Agent](actions/export-agent.md) | read | Exports an agent from Google Dialogflow. |
| [Get Agent](actions/get-agent.md) | read | Retrieves an agent from Google Dialogflow. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from Google Dialogflow. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Google Dialogflow. |
| [Validate Agent](actions/validate-agent.md) | read | Validates an agent in Google Dialogflow. |

### Agent Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Agent Validation Result](actions/get-agent-validation-result.md) | read | Retrieves an agent validation result from Google Dialogflow. |

### Entity Type

| Action | Operation | Description |
| --- | --- | --- |
| [Create Entity Type](actions/create-entity-type.md) | create | Creates a new entity type in Google Dialogflow. |
| [Delete Entity Type](actions/delete-entity-type.md) | delete | Deletes an existing entity type from Google Dialogflow. |
| [Get Entity Type](actions/get-entity-type.md) | read | Retrieves an entity type from Google Dialogflow. |
| [List Entity Types](actions/list-entity-types.md) | read | Retrieves entity types from Google Dialogflow. |
| [Update Entity Type](actions/update-entity-type.md) | update | Updates an existing entity type in Google Dialogflow. |

### Flow

| Action | Operation | Description |
| --- | --- | --- |
| [Create Flow](actions/create-flow.md) | create | Creates a new flow in Google Dialogflow. |
| [Delete Flow](actions/delete-flow.md) | delete | Deletes an existing flow from Google Dialogflow. |
| [Export Flow](actions/export-flow.md) | read | Exports a flow from Google Dialogflow. |
| [Get Flow](actions/get-flow.md) | read | Retrieves a flow from Google Dialogflow. |
| [Import Flow](actions/import-flow.md) | create | Imports a flow into Google Dialogflow. |
| [List Flows](actions/list-flows.md) | read | Retrieves flows from Google Dialogflow. |
| [Train Flow](actions/train-flow.md) | update | Trains a flow in Google Dialogflow. |
| [Update Flow](actions/update-flow.md) | update | Updates an existing flow in Google Dialogflow. |
| [Validate Flow](actions/validate-flow.md) | read | Validates a flow in Google Dialogflow. |

### Flow Validation Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Flow Validation Result](actions/get-flow-validation-result.md) | read | Retrieves a flow validation result from Google Dialogflow. |

### Intent

| Action | Operation | Description |
| --- | --- | --- |
| [Create Intent](actions/create-intent.md) | create | Creates a new intent in Google Dialogflow. |
| [Delete Intent](actions/delete-intent.md) | delete | Deletes an existing intent from Google Dialogflow. |
| [Get Intent](actions/get-intent.md) | read | Retrieves an intent from Google Dialogflow. |
| [List Intents](actions/list-intents.md) | read | Retrieves intents from Google Dialogflow. |
| [Update Intent](actions/update-intent.md) | update | Updates an existing intent in Google Dialogflow. |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Location](actions/get-location.md) | read | Retrieves a location from Google Dialogflow. |
| [List Locations](actions/list-locations.md) | read | Retrieves locations from Google Dialogflow. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in Google Dialogflow. |
| [Delete Page](actions/delete-page.md) | delete | Deletes an existing page from Google Dialogflow. |
| [Get Page](actions/get-page.md) | read | Retrieves a page from Google Dialogflow. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from Google Dialogflow. |
| [Update Page](actions/update-page.md) | update | Updates an existing page in Google Dialogflow. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Google Dialogflow. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Google Dialogflow. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Google Dialogflow. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Google Dialogflow. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Google Dialogflow. |

