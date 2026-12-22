# DirectIQ Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model DirectIQ expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-bounce-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## DirectIQ actions that support pagination

- [Get bounce report](actions/get-bounce-report.md)
- [Get click report](actions/get-click-report.md)
- [Get complaint report](actions/get-complaint-report.md)
- [Get domain report](actions/get-domain-report.md)
- [Get email client report](actions/get-email-client-report.md)
- [Get open report](actions/get-open-report.md)
- [Get opens from social media campaign](actions/get-opens-from-social-media-campaign.md)
- [Get recipient report](actions/get-recipient-report.md)
- [Get unsubscribe report](actions/get-unsubscribe-report.md)
- [List Contacts](actions/list-contacts.md)
