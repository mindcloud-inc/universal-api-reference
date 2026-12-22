# <img src="https://images.mindcloud.co/apps/icons/favicon-doc-mega-api-app-br-48x48_1776106574565.png" alt="Megaapi Start logo" width="28" height="28"> Megaapi Start: Universal API

Send WhatsApp messages, manage instances, webhooks, chats, and groups

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/megaapiStart/latest
- **Category:** Communication / Team Messaging
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://megaapi.io
- **Vendor API docs:** https://doc.mega-api.app.br

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Connection Status](actions/get-connection-status.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/megaapiStart/actions/get-connection-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Connection Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Connection Status](actions/get-connection-status.md) | read | Retrieves WhatsApp connection status from Megaapi Start. |

