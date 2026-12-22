# <img src="https://images.mindcloud.co/apps/icons/callingly_1782742288271.png" alt="Callingly logo" width="28" height="28"> Callingly: Universal API

Call, text, and route inbound leads for your sales team

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/callingly/latest
- **Category:** Support / Contact Center
- **Actions:** 28
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://callingly.com
- **Vendor API docs:** https://help.callingly.com/article/38-callingly-api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Teams](actions/list-teams.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/callingly/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (28)

### Call

| Action | Operation | Description |
| --- | --- | --- |
| [Create Call](actions/create-call.md) | create | Creates a call in Callingly. |
| [Get Call](actions/get-call.md) | read | Retrieves a call from Callingly. |
| [List Calls](actions/list-calls.md) | read | Retrieves calls from Callingly. |

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Create Client](actions/create-client.md) | create | Creates a client in Callingly. |
| [Delete Client](actions/delete-client.md) | delete | Deletes a client from Callingly. |
| [List Clients](actions/list-clients.md) | read | Retrieves clients from Callingly. |
| [Set Client Active Status](actions/set-client-active-status.md) | update | Updates a client's active status in Callingly. |

### Lead

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Lead](actions/delete-lead.md) | delete | Deletes a lead from Callingly. |
| [Get Lead](actions/get-lead.md) | read | Retrieves a lead from Callingly. |
| [List Leads](actions/list-leads.md) | read | Retrieves leads from Callingly. |
| [Update Lead](actions/update-lead.md) | update | Updates a lead in Callingly. |

### Team

| Action | Operation | Description |
| --- | --- | --- |
| [Create Team](actions/create-team.md) | create | Creates a team in Callingly. |
| [Get Team](actions/get-team.md) | read | Retrieves a team from Callingly. |
| [List Teams](actions/list-teams.md) | read | Retrieves teams from Callingly. |

### Teams

| Action | Operation | Description |
| --- | --- | --- |
| [List Team Agents](actions/list-team-agents.md) | read | Retrieves team agents from Callingly. |
| [Remove Team Agent](actions/remove-team-agent.md) | delete | Deletes a team agent from Callingly. |
| [Replace Team Agents](actions/replace-team-agents.md) | update | Updates team agents in Callingly. |
| [Update Team Agent Settings](actions/update-team-agent-settings.md) | update | Updates team agent settings in Callingly. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Create Agent](actions/create-agent.md) | create | Creates an agent in Callingly. |
| [Get Agent Schedule](actions/get-agent-schedule.md) | read | Retrieves an agent schedule from Callingly. |
| [List Agents](actions/list-agents.md) | read | Retrieves agents from Callingly. |
| [Update Agent](actions/update-agent.md) | update | Updates an agent in Callingly. |
| [Update Agent Schedule](actions/update-agent-schedule.md) | update | Updates an agent schedule in Callingly. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a webhook in Callingly. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes a webhook from Callingly. |
| [Get Webhook](actions/get-webhook.md) | read | Retrieves a webhook from Callingly. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Callingly. |
| [Update Webhook](actions/update-webhook.md) | update | Updates a webhook in Callingly. |

