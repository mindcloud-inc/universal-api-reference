# FBI Most Wanted: Universal API

Access public wanted-person and case records from the FBI Wanted program through the official FBI Wanted API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fBIMostWanted/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fbi.gov/wanted
- **Vendor API docs:** https://www.fbi.gov/wanted/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Wanted Records](actions/list-wanted-records.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fBIMostWanted/actions/list-wanted-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Wanted Record

| Action | Operation | Description |
| --- | --- | --- |
| [List Wanted Records](actions/list-wanted-records.md) | read | Retrieves wanted records from FBI Most Wanted. |

