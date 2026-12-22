# Fabric: Get Upload URL

Retrieves an upload URL from Fabric.

```
POST https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-upload-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fabric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-upload-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "filename": "Ava Chen",
    "size": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-upload-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "filename": "Ava Chen",
      "size": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filename` | string | yes | Name of the file to upload to Fabric. |
| `size` | number | yes | Size of the file in bytes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "headers": {
        "contentDisposition": "string"
      },
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `headers` | object |  |
| `headers.contentDisposition` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Fabric API, this operation is `GET /v2/upload` (base URL `https://api.fabric.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-upload-url.md) for the provider-specific parameters and requirements.

