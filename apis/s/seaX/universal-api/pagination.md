# SeaX Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model SeaX expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seaX/actions/list-auto-dialer-campaign-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "autoDialerCampaignId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## SeaX actions that support pagination

- [List Auto Dialer Campaign Logs](actions/list-auto-dialer-campaign-logs.md)
- [List Auto Dialer Campaigns](actions/list-auto-dialer-campaigns.md)
- [List Campaign Logs](actions/list-campaign-logs.md)
- [List Campaigns](actions/list-campaigns.md)
- [List Contacts](actions/list-contacts.md)
- [List Conversations](actions/list-conversations.md)
