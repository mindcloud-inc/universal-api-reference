# Zip Archive API app: Extract ZIP Archive

Extracts a ZIP archive in Zip Archive API app.

```
POST https://connect.mindcloud.co/v2/universal/apps/zipArchiveAPIApp/actions/extract-zip-archive/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zip Archive API app `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zipArchiveAPIApp/actions/extract-zip-archive/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "https://github.com/githubtraining/hellogitworld/archive/refs/heads/master.zip"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | string | yes | Public URL of the ZIP file to extract. Example: `https://github.com/githubtraining/hellogitworld/archive/refs/heads/master.zip`. |
| `password` | string | no | Optional password for encrypted ZIP files. Example: `123456`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": {
        "data": [
          [
            1
          ]
        ],
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | object | Raw extracted archive response payload encoded as a Buffer wrapper. |
| `response.data[]` | array<number> | Raw extraction response bytes. |
| `response.type` | string | Runtime wrapper type for the binary extraction response. |

## Native endpoint

Through the native Zip Archive API app API, this operation is `POST /extract` (base URL `https://api.archiveapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-zip-archive.md) for the provider-specific parameters and requirements.

