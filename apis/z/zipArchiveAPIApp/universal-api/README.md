# <img src="https://images.mindcloud.co/apps/icons/zip-archive-apiapp_1773432679223.png" alt="Zip Archive API app logo" width="28" height="28"> Zip Archive API app: Universal API

Create and extract ZIP archives from files and URLs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/zipArchiveAPIApp/latest
- **Category:** Content & Files / Storage
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.archiveapi.com
- **Vendor API docs:** https://archiveapi.com/rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Extract ZIP Archive](actions/extract-zip-archive.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipArchiveAPIApp/actions/extract-zip-archive/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "https://github.com/githubtraining/hellogitworld/archive/refs/heads/master.zip"
  }
}'
```

## Actions (2)

### Archive Contents

| Action | Operation | Description |
| --- | --- | --- |
| [Extract ZIP Archive](actions/extract-zip-archive.md) | read | Extracts a ZIP archive in Zip Archive API app. |

### Zip Archive

| Action | Operation | Description |
| --- | --- | --- |
| [Create ZIP Archive](actions/create-zip-archive.md) | create | Creates a ZIP archive in Zip Archive API app. |

