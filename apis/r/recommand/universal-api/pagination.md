# Recommand Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Recommand expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recommand/actions/inbox/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Recommand actions that support pagination

- [Inbox](actions/inbox.md)
- [List Companies](actions/list-companies.md)
- [List Company Document Types](actions/list-company-document-types.md)
- [List Company Identifiers](actions/list-company-identifiers.md)
- [List Company Notification Email Addresses](actions/list-company-notification-email-addresses.md)
- [List Customers](actions/list-customers.md)
- [List Documents](actions/list-documents.md)
- [List Labels](actions/list-labels.md)
- [List Suppliers](actions/list-suppliers.md)
- [List Webhooks](actions/list-webhooks.md)
- [Search Directory](actions/search-directory.md)
- [Verify Recipient](actions/verify-recipient.md)
