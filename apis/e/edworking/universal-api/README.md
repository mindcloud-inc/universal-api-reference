# <img src="https://images.mindcloud.co/apps/icons/edworking_1775671247179.png" alt="Edworking logo" width="28" height="28"> Edworking: Universal API

Edworking is an all-in-one productivity platform for tasks, chats, files, video calls, and team collaboration.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/edworking/latest
- **Category:** Productivity / Project Management
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://edworking.com
- **Vendor API docs:** https://edworking.com/api/overview/get-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Notifications](actions/list-notifications.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/edworking/actions/list-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Notification

| Action | Operation | Description |
| --- | --- | --- |
| [List Notifications](actions/list-notifications.md) | read | Retrieves notifications from Edworking, optionally filtered by project. |

