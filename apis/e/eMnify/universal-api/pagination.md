# EMnify Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model EMnify expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/list-application-tokens/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authToken": "Paste the auth_token from Retrieve Authentication Token"
  },
  "limit": 25,
  "offset": 0
}'
```

## EMnify actions that support pagination

- [List Application Tokens](actions/list-application-tokens.md)
- [List Endpoint Events](actions/list-endpoint-events.md)
- [List Endpoints](actions/list-endpoints.md)
- [List Events](actions/list-events.md)
- [List SIMs](actions/list-sims.md)
