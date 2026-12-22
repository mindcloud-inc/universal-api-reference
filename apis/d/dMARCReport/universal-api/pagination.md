# DMARC Report Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model DMARC Report expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-aggregate-report-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "domainId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

## DMARC Report actions that support pagination

- [Get Aggregate Report Records](actions/get-aggregate-report-records.md)
- [List Account Domains](actions/list-account-domains.md)
- [List Accounts](actions/list-accounts.md)
- [List Aggregate Reports](actions/list-aggregate-reports.md)
- [List Domains](actions/list-domains.md)
- [List Forensic Reports](actions/list-forensic-reports.md)
- [List MTA-STS Failure Details](actions/list-mta-sts-failure-details.md)
- [List MTA-STS Reports](actions/list-mta-sts-reports.md)
