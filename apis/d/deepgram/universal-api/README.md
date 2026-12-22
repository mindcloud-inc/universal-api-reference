# <img src="https://images.mindcloud.co/apps/icons/favicon-5_1774021821127.png" alt="Deepgram logo" width="28" height="28"> Deepgram: Universal API

Transcribe speech, generate audio, analyze text, and manage voice agents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/deepgram/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.deepgram.com
- **Vendor API docs:** https://developers.deepgram.com/reference/deepgram-api-overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Token Details](actions/get-token-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepgram/actions/get-token-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Temporary Token](actions/generate-temporary-token.md) | create | Creates a temporary token in Deepgram. |
| [Get Token Details](actions/get-token-details.md) | read | Retrieves API token details from Deepgram. |

### API Keys

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project Key](actions/create-project-key.md) | create | Creates a new project API key in Deepgram. |
| [Get Project Key](actions/get-project-key.md) | read | Retrieves a project API key from Deepgram. |
| [List Project Keys](actions/list-project-keys.md) | read | Retrieves project API keys from Deepgram. |

### Invitations

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Invites](actions/list-project-invites.md) | read | Retrieves project invites from Deepgram. |

### Models

| Action | Operation | Description |
| --- | --- | --- |
| [Get Available Model](actions/get-available-model.md) | read | Retrieves an available model from Deepgram. |
| [Get Project Model](actions/get-project-model.md) | read | Retrieves a project model from Deepgram. |
| [List All Available Models](actions/list-all-available-models.md) | read | Retrieves available models from Deepgram. |
| [List Project Models](actions/list-project-models.md) | read | Retrieves project models from Deepgram. |

### Orders

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Purchases](actions/list-project-purchases.md) | read | Retrieves project purchases from Deepgram. |

### Permissions

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Member Scopes](actions/list-project-member-scopes.md) | read | Retrieves project member scopes from Deepgram. |

### Prices

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Balance](actions/get-project-balance.md) | read | Retrieves a project balance from Deepgram. |
| [Get Project Balances](actions/get-project-balances.md) | read | Retrieves project balances from Deepgram. |

### Projects

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project](actions/get-project.md) | read | Retrieves a project from Deepgram. |
| [List Projects](actions/list-projects.md) | read | Retrieves projects from Deepgram. |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Billing Breakdown](actions/get-project-billing-breakdown.md) | read | Retrieves a project billing breakdown from Deepgram. |
| [Get Project Usage](actions/get-project-usage.md) | read | Retrieves project usage from Deepgram. |
| [Get Project Usage Breakdown](actions/get-project-usage-breakdown.md) | read | Retrieves a project usage breakdown from Deepgram. |
| [List Project Billing Fields](actions/list-project-billing-fields.md) | read | Retrieves project billing fields from Deepgram. |
| [List Project Usage Fields](actions/list-project-usage-fields.md) | read | Retrieves project usage fields from Deepgram. |

### Service Requests

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Request](actions/get-project-request.md) | read | Retrieves a project request from Deepgram. |
| [List Project Requests](actions/list-project-requests.md) | read | Retrieves project requests from Deepgram. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [List Project Members](actions/list-project-members.md) | read | Retrieves project members from Deepgram. |

