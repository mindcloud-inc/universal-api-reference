# MailerLite Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model MailerLite expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailerLite/actions/get-automation-subscriber-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "automationId": "123456789",
    "filter[status]": "completed"
  },
  "limit": 25,
  "offset": 0
}'
```

## MailerLite actions that support pagination

- [Get Automation Subscriber Activity](actions/get-automation-subscriber-activity.md)
- [Get Subscriber Activity](actions/get-subscriber-activity.md)
- [List Automations](actions/list-automations.md)
- [List Campaigns](actions/list-campaigns.md)
- [List Fields](actions/list-fields.md)
- [List Groups](actions/list-groups.md)
- [List Segments](actions/list-segments.md)
- [List Subscribers](actions/list-subscribers.md)
