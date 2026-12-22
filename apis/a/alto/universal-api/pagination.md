# Alto Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Alto expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alto/actions/filter-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Alto actions that support pagination

- [Filter Inventory](actions/filter-inventory.md)
- [Filter Listings](actions/filter-listings.md)
- [Get All Contacts](actions/get-all-contacts.md)
- [Get Branches](actions/get-branches.md)
- [Get Documents](actions/get-documents.md)
- [Get Inventory](actions/get-inventory.md)
- [Get Inventory Documents](actions/get-inventory-documents.md)
- [Get Inventory Tenancies](actions/get-inventory-tenancies.md)
- [Get Landlords](actions/get-landlords.md)
- [Get Leads](actions/get-leads.md)
- [Get Negotiator Appointments](actions/get-negotiator-appointments.md)
- [Get Negotiators](actions/get-negotiators.md)
- [Get Owners](actions/get-owners.md)
- [Get Suppliers](actions/get-suppliers.md)
- [Get Tenancies](actions/get-tenancies.md)
- [Get Valuations](actions/get-valuations.md)
- [Search Contacts](actions/search-contacts.md)
- [Search Inventory](actions/search-inventory.md)
