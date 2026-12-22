# <img src="https://images.mindcloud.co/apps/icons/expert-texting_1775594736134.png" alt="ExpertTexting logo" width="28" height="28"> ExpertTexting: Universal API

ExpertTexting lets users send SMS and MMS messages, check delivery status, read unread inbox replies, and view account balance through the provider's published REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/expertTexting/latest
- **Category:** Support / Contact Center
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.experttexting.com
- **Vendor API docs:** https://www.experttexting.com/appv2/documentation/index/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Check Balance](actions/check-balance.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expertTexting/actions/check-balance/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Messages

| Action | Operation | Description |
| --- | --- | --- |
| [Check Message Status](actions/check-message-status.md) | read | Retrieves message status from ExpertTexting by message ID. |
| [List Unread Inbox Messages](actions/list-unread-inbox-messages.md) | read | Retrieves unread inbox messages from ExpertTexting. |
| [Send MMS](actions/send-mms.md) | create | Creates an MMS message in ExpertTexting. |
| [Send SMS](actions/send-sms.md) | create | Creates an SMS message in ExpertTexting. |
| [Send Unicode SMS](actions/send-unicode-sms.md) | create | Creates a Unicode SMS message in ExpertTexting. |

### Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Check Balance](actions/check-balance.md) | read | Retrieves account balance from ExpertTexting. |

