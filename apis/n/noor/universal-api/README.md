# <img src="https://images.mindcloud.co/apps/icons/app-icon3x_1775668552097.png" alt="Noor logo" width="28" height="28"> Noor: Universal API

Chat, collaborate, and share updates with your team

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/noor/latest
- **Category:** Communication / Team Messaging
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://noor.to
- **Vendor API docs:** https://usenoor.notion.site/Noor-Docs-48ff40fb312547a0aedfd5c0450d7a59

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Space Members](actions/list-space-members.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/noor/actions/list-space-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Send Message](actions/send-message.md) | create | Creates a message in a Noor thread. |

### Space Member

| Action | Operation | Description |
| --- | --- | --- |
| [List Space Members](actions/list-space-members.md) | read | Retrieves members for a Noor space. |

