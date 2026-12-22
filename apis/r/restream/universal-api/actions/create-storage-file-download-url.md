# Restream: Create Storage File Download URL

Generates a download URL for a storage file in Restream.

```
POST https://connect.mindcloud.co/v2/universal/apps/restream/actions/create-storage-file-download-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Restream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/restream/actions/create-storage-file-download-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/restream/actions/create-storage-file-download-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileId` | string | yes | The ID of the storage file whose download URL to generate. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "downloadUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `downloadUrl` | string |  |

## Native endpoint

Through the native Restream API, this operation is `POST /user/storage/files/:fileId/download-url` (base URL `https://api.restream.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-storage-file-download-url.md) for the provider-specific parameters and requirements.

