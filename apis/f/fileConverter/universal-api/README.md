# <img src="https://images.mindcloud.co/apps/icons/file-converter-icon_1782393402002.png" alt="File Converter logo" width="28" height="28"> File Converter: Universal API

Convert files to Base64, Binary, or raw string.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fileConverter/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Convert File](actions/convert-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileConverter/actions/convert-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string",
    "outputFormat": "string"
  }
}'
```

## Actions (1)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Convert File](actions/convert-file.md) | read | Convert a file to a specific format |

