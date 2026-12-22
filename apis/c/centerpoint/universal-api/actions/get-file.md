# Centerpoint: Get File



```
POST https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Centerpoint `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "FILE_ID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centerpoint/actions/get-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "FILE_ID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `FILE_ID` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "createdAt": "string",
        "deletedAt": {},
        "height": {},
        "latitude": 1,
        "longitude": 1,
        "mimeType": "string",
        "thumbnailUrl": "https://example.com",
        "title": {},
        "updatedAt": "string",
        "url": "https://example.com",
        "variety": "string",
        "width": {}
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.createdAt` | string |  |
| `attributes.deletedAt` | object |  |
| `attributes.height` | object |  |
| `attributes.latitude` | number |  |
| `attributes.longitude` | number |  |
| `attributes.mimeType` | string |  |
| `attributes.thumbnailUrl` | string |  |
| `attributes.title` | object |  |
| `attributes.updatedAt` | string |  |
| `attributes.url` | string |  |
| `attributes.variety` | string |  |
| `attributes.width` | object |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Centerpoint API, this operation is `GET files/:FILE_ID` (base URL `https://api.centerpointconnect.io/centerpoint/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file.md) for the provider-specific parameters and requirements.

