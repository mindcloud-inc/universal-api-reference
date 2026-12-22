# UpGuard Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model UpGuard expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upGuard/actions/get-portfolio-risk-profile-overview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## UpGuard actions that support pagination

- [Get Portfolio Risk Profile Overview](actions/get-portfolio-risk-profile-overview.md)
- [List Monitored Vendor Risk Changes](actions/list-monitored-vendor-risk-changes.md)
- [List Monitored Vendors](actions/list-monitored-vendors.md)
- [List Onboarding Requests](actions/list-onboarding-requests.md)
- [List Vendor Domains](actions/list-vendor-domains.md)
- [List Vendor IPs](actions/list-vendor-ips.md)
