# <img src="https://images.mindcloud.co/apps/icons/send-app_1774462906304.png" alt="SendApp logo" width="28" height="28"> SendApp: Universal API

Send WhatsApp text, media, template, and template-list operations through the SendApp Official API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sendApp/latest
- **Category:** Communication / Team Messaging
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://official.sendapp.cloud
- **Vendor API docs:** https://official.sendapp.cloud/apiv3/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Templates](actions/list-templates.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendApp/actions/list-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Send Media Message](actions/send-media-message.md) | create |  |
| [Send Template Message](actions/send-template-message.md) | create |  |
| [Send Text Message](actions/send-text-message.md) | create |  |

### Templates

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read |  |

