# Paradym Universal API Pagination

Paginated list actions accept `limit` and `offset` in the JSON body. MindCloud translates them into whatever pagination model Paradym expects, so the request shape stays the same even when the native API uses pages or cursors.

| Body field | Description |
| --- | --- |
| `limit` | Maximum number of records to return |
| `offset` | Number of records to skip |

Start with `"offset": 0`, add `limit` to the offset after each page, and stop when a page returns fewer rows than requested.

## Example

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paradym/actions/list-certificates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Paradym actions that support pagination

- [List Certificates](actions/list-certificates.md)
- [List DIDs](actions/list-dids.md)
- [List Issued Credentials](actions/list-issued-credentials.md)
- [List Mdoc Credential Templates](actions/list-mdoc-credential-templates.md)
- [List Presentation Templates](actions/list-presentation-templates.md)
- [List Project Members](actions/list-project-members.md)
- [List Projects](actions/list-projects.md)
- [List Sd-Jwt Vc Credential Templates](actions/list-sd-jwt-vc-credential-templates.md)
- [List Trusted Entities](actions/list-trusted-entities.md)
- [List Webhooks](actions/list-webhooks.md)
