# <img src="https://images.mindcloud.co/apps/icons/fileio_1777545132763.png" alt="File.io logo" width="28" height="28"> File.io: Universal API

Share, manage, and retrieve temporary files through File.io's public REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fileio/latest
- **Category:** Content & Files / Storage
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.file.io/
- **Vendor API docs:** https://www.file.io/developers

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Files](actions/list-files.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileio/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (6)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a file from File.io by key. |
| [Download File](actions/download-file.md) | read | Downloads a file from File.io by key. |
| [List Files](actions/list-files.md) | read | Retrieves files from File.io. |
| [Replace File](actions/replace-file.md) | update | Updates a file in File.io, resetting omitted fields. |
| [Update File](actions/update-file.md) | update | Updates a file in File.io, retaining omitted fields. |
| [Upload File](actions/upload-file.md) | create | Uploads a file to File.io. |

