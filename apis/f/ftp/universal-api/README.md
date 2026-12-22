# FTP: Universal API

FTP through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ftp/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://www.npmjs.com/package/ftp

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Delete File](actions/delete-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ftp/actions/delete-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete |  |

