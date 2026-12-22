# Text to pdf: Download File

Retrieves a file from Text to PDF by file ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/download-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Text to pdf `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/download-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "arguments": {},
    "arguments.fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/textToPdf/actions/download-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "arguments": {},
      "arguments.fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `arguments` | object | yes | Tool input arguments object. |
| `arguments.fileId` | string | yes | Unique file id returned from upload or conversion. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `arguments.download` | list | no | Download behavior: attachment or inline. One of: `Attachment`, `Inline`. Default: `attachment`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "content": {
          "mimetype": "string",
          "name": "Ava Chen",
          "s3url": "https://example.com"
        }
      },
      "error": "string",
      "successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.content.mimetype` | string | Downloaded file MIME type. |
| `data.content.name` | string | Downloaded file name. |
| `data.content.s3url` | string | Temporary downloadable file URL. |
| `error` | string | Error message when execution fails. |
| `successful` | boolean | Whether the Composio tool execution succeeded. |

## Native endpoint

Through the native Text to pdf API, this operation is `POST /tools/execute/TEXT_TO_PDF_DOWNLOAD_FILE` (base URL `https://backend.composio.dev/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-file.md) for the provider-specific parameters and requirements.

