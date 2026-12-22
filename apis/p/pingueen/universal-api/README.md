# <img src="https://images.mindcloud.co/apps/icons/pingueen_1774905035157.png" alt="Pingueen logo" width="28" height="28"> Pingueen: Universal API

Manage WhatsApp clients, messages, and templates

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pingueen/latest
- **Category:** Communication / Team Messaging
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://pingup.ai
- **Vendor API docs:** https://etinet.gitbook.io/pingueen/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Clients](actions/list-clients.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pingueen/actions/list-clients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (15)

### Client

| Action | Operation | Description |
| --- | --- | --- |
| [Assign Client Agents](actions/assign-client-agents.md) | update |  |
| [Create Client](actions/create-client.md) | create |  |
| [Delete Client](actions/delete-client.md) | delete |  |
| [List Clients](actions/list-clients.md) | read |  |
| [Update Client](actions/update-client.md) | update |  |

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Interactive Message](actions/send-interactive-message.md) | create |  |
| [Send Interactive Template](actions/send-interactive-template.md) | create |  |
| [Send Media Message](actions/send-media-message.md) | create |  |
| [Send Media Template](actions/send-media-template.md) | create |  |
| [Send Text Message](actions/send-text-message.md) | create |  |
| [Send Text Template](actions/send-text-template.md) | create |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [Create Template](actions/create-template.md) | create |  |
| [Delete Template](actions/delete-template.md) | delete |  |
| [List Templates](actions/list-templates.md) | read |  |

### User Profile

| Action | Operation | Description |
| --- | --- | --- |
| [Get User Info](actions/get-user-info.md) | read |  |

