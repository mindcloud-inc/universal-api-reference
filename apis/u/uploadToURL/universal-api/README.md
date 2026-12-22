# <img src="https://images.mindcloud.co/apps/icons/upload-to-url_1775075005939.png" alt="Upload to URL logo" width="28" height="28"> Upload to URL: Universal API

Upload, host, and manage files with instant public CDN URLs via Upload to URL's REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/uploadToURL/latest
- **Category:** Content & Files / Storage
- **Actions:** 4
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://uploadtourl.com
- **Vendor API docs:** https://uploadtourl.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get File Information](actions/get-file-information.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uploadToURL/actions/get-file-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

## Actions (4)

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete |  |
| [Get File Information](actions/get-file-information.md) | read |  |
| [Upload File](actions/upload-file.md) | create |  |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Publish HTML](actions/publish-html.md) | create |  |

