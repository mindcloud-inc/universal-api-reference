# Bulldog-WP Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Bulldog-WP expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/get-campaign-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## Bulldog-WP actions that support pagination

- [List campaign contacts](actions/get-campaign-contacts.md)
- [Get campaigns](actions/get-campaigns.md)
- [Search chat messages](actions/get-chat-messages.md)
- [Search chats](actions/get-device-chats.md)
- [List contacts](actions/get-device-contacts.md)
- [Search inbound files](actions/get-device-files.md)
- [Get numbers](actions/get-devices.md)
- [List labels](actions/get-labels.md)
- [Get users](actions/get-team-users.md)
- [List templates](actions/get-templates.md)
- [Get messaging prices](actions/get-waba-prices.md)
- [Get webhook logs](actions/get-webhook-logs.md)
- [Get webhooks](actions/get-webhooks.md)
- [Search files](actions/search-files.md)
- [Search messages](actions/search-messages.md)
