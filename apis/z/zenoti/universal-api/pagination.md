# Zenoti Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Zenoti expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/get-package-benefits-detail-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Zenoti actions that support pagination

- [Get Package Benefits Detail Report](actions/get-package-benefits-detail-report.md)
- [Get Sales Accrual Report](actions/get-sales-accrual-report.md)
- [List Appointments By Guest](actions/list-appointments-by-guest.md)
- [Get Appointments Report](actions/list-appointments-flat-file.md)
- [List Center Employee Schedules](actions/list-center-employee-schedules.md)
- [List Center Membership Details](actions/list-center-membership-details.md)
- [List Centers](actions/list-centers.md)
- [Get Collections Report](actions/list-collections.md)
- [List Employees](actions/list-employees.md)
- [List Guest Memberships](actions/list-guest-memberships.md)
- [Get Memberships Report](actions/list-memberships.md)
- [List Purchases By Guest](actions/list-purchases-by-guest.md)
- [Get Sales Report](actions/list-sales.md)
- [List Services](actions/list-services.md)
- [List Therapists](actions/list-therapists.md)
