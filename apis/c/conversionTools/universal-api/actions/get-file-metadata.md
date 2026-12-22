# Conversion Tools: Get File Metadata

Retrieves file metadata from Conversion Tools.

```
POST https://connect.mindcloud.co/v2/universal/apps/conversionTools/actions/get-file-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Conversion Tools `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/conversionTools/actions/get-file-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "b9bc512328764d5da56952ca39f82419"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/conversionTools/actions/get-file-metadata/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "b9bc512328764d5da56952ca39f82419"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes | The file ID to inspect. Example: `b9bc512328764d5da56952ca39f82419`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "name": "Ava Chen",
      "previewData": "string",
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `name` | string | Provider filename. |
| `previewData` | string | Provider preview text when available. |
| `size` | number | File size in bytes. |

## Native endpoint

Through the native Conversion Tools API, this operation is `GET /files/:fileId/info` (base URL `https://api.conversiontools.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-metadata.md) for the provider-specific parameters and requirements.

