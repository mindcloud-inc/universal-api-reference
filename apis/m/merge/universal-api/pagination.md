# Merge Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Merge expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merge/actions/list-accounting-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountToken": "linked-account-token"
  },
  "limit": 25,
  "offset": 0
}'
```

## Merge actions that support pagination

- [List Accounting Invoices](actions/list-accounting-invoices.md)
- [List Accounting Linked Accounts](actions/list-accounting-linked-accounts.md)
- [List Accounting Payments](actions/list-accounting-payments.md)
- [List ATS Candidates](actions/list-ats-candidates.md)
- [List ATS Jobs](actions/list-ats-jobs.md)
- [List ATS Linked Accounts](actions/list-ats-linked-accounts.md)
- [List CRM Accounts](actions/list-crm-accounts.md)
- [List CRM Contacts](actions/list-crm-contacts.md)
- [List CRM Linked Accounts](actions/list-crm-linked-accounts.md)
- [List HRIS Companies](actions/list-hris-companies.md)
- [List HRIS Employees](actions/list-hris-employees.md)
- [List HRIS Linked Accounts](actions/list-hris-linked-accounts.md)
- [List Ticketing Linked Accounts](actions/list-ticketing-linked-accounts.md)
- [List Ticketing Tickets](actions/list-ticketing-tickets.md)
- [List Ticketing Users](actions/list-ticketing-users.md)
