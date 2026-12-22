# RingCentral Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model RingCentral expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ringCentral/actions/list-company-call-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "~"
  },
  "limit": 25,
  "offset": 0
}'
```

## RingCentral actions that support pagination

- [List Company Call Records](actions/list-company-call-records.md)
- [List Company Phone Numbers](actions/list-company-phone-numbers.md)
- [List Extension Phone Numbers](actions/list-extension-phone-numbers.md)
- [List Extensions](actions/list-extensions.md)
- [List Messages](actions/list-messages.md)
- [List User Call Records](actions/list-user-call-records.md)
