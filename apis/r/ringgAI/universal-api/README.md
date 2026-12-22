# <img src="https://images.mindcloud.co/apps/icons/ringg-ai_1774021990073.png" alt="Ringg AI logo" width="28" height="28"> Ringg AI: Universal API

Manage Ringg AI assistants, calls, campaigns, and analytics

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ringgAI/latest
- **Category:** Support / Contact Center
- **Actions:** 31
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ringg.ai
- **Vendor API docs:** https://docs.ringg.ai/api-reference/quick-start/guide

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Workspace Info](actions/get-workspace-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringgAI/actions/get-workspace-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (31)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Regenerate API Key](actions/regenerate-api-key.md) | update | Regenerates the API key for a Ringg AI workspace. |

### Assistant

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates an agent in Ringg AI. |
| [Delete Assistant](actions/delete-assistant.md) | delete | Archives an assistant in Ringg AI. |
| [Edit Assistant](actions/edit-assistant.md) | update | Updates an existing assistant in Ringg AI. |
| [Get Assistant By ID](actions/get-assistant-by-id.md) | read | Retrieves an assistant from Ringg AI by ID. |
| [Get Assistants](actions/get-assistants.md) | read | Retrieves assistants from Ringg AI. |
| [Update Agent](actions/update-agent.md) | update | Updates an existing agent in Ringg AI. |

### Assistant Voice

| Action | Operation | Description |
| --- | --- | --- |
| [Get Assistant Voices](actions/get-assistant-voices.md) | read | Retrieves assistant voices from Ringg AI. |

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Get Call Details](actions/get-call-details.md) | read | Retrieves call details from Ringg AI. |
| [Get Call History](actions/get-call-history.md) | read | Retrieves call history from Ringg AI. |
| [Initiate Individual Call](actions/initiate-individual-call.md) | create | Initiates an individual outbound call in Ringg AI. |

### Call Export

| Action | Operation | Description |
| --- | --- | --- |
| [Download Call History](actions/download-call-history.md) | read | Downloads call history from Ringg AI as CSV. |

### Campaign

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Campaigns](actions/get-all-campaigns.md) | read | Retrieves campaigns from Ringg AI. |
| [Start Campaign](actions/start-campaign.md) | create | Starts a campaign in Ringg AI. |
| [Terminate Calls by Call IDs](actions/terminate-calls-by-call-ids.md) | update | Terminates active Ringg AI calls by call IDs. |

### Campaign Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Drill-Down Analytics](actions/get-drill-down-analytics.md) | read | Retrieves drill-down analytics from Ringg AI. |

### Campaign Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Upload Campaign Contact List](actions/upload-campaign-contact-list.md) | create | Uploads a campaign contact list to Ringg AI. |

### Classification Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Classification Analytics](actions/get-classification-analytics.md) | read | Retrieves classification analytics from Ringg AI. |

### Contact List

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Contact List](actions/delete-contact-list.md) | delete | Deletes a contact list from Ringg AI. |

### Duration Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Duration Distribution](actions/get-duration-distribution.md) | read | Retrieves duration distribution analytics from Ringg AI. |

### Knowledge Base

| Action | Operation | Description |
| --- | --- | --- |
| [Create Knowledge Base](actions/create-knowledge-base.md) | create | Creates a knowledge base in Ringg AI. |
| [Delete Knowledge Base](actions/delete-knowledge-base.md) | delete | Deletes a knowledge base from Ringg AI. |
| [Edit Knowledge Base](actions/edit-knowledge-base.md) | update | Updates an existing knowledge base in Ringg AI. |
| [Get All Knowledge Bases](actions/get-all-knowledge-bases.md) | read | Retrieves knowledge bases from Ringg AI. |
| [Get Knowledge Base by ID](actions/get-knowledge-base-by-id.md) | read | Retrieves a knowledge base from Ringg AI by ID. |

### Number Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Number Analytics](actions/get-number-analytics.md) | read | Retrieves number analytics from Ringg AI. |

### Platform Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Platform Analytics](actions/get-platform-analytics.md) | read | Retrieves platform analytics from Ringg AI. |

### Workspace

| Action | Operation | Description |
| --- | --- | --- |
| [Get All User Workspaces](actions/get-all-user-workspaces.md) | read | Retrieves user workspaces from Ringg AI. |
| [Get Workspace Info](actions/get-workspace-info.md) | read | Retrieves workspace information from Ringg AI. |

### Workspace Number

| Action | Operation | Description |
| --- | --- | --- |
| [Get Workspace Numbers](actions/get-workspace-numbers.md) | read | Retrieves workspace numbers from Ringg AI. |

### Workspace User

| Action | Operation | Description |
| --- | --- | --- |
| [List Workspace Users](actions/list-workspace-users.md) | read | Retrieves workspace users from Ringg AI. |

