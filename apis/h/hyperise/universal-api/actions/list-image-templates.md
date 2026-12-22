# Hyperise: List Image Templates

Retrieves image templates from Hyperise.

```
POST https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-image-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hyperise `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-image-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperise/actions/list-image-templates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "baseUrl": "https://example.com",
          "createdAt": "string",
          "height": 1,
          "id": 1,
          "imageHash": "string",
          "imageUrl": "https://example.com",
          "name": "Ava Chen",
          "previewImage": "string",
          "updatedAt": "string",
          "width": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].baseUrl` | string |  |
| `data[].createdAt` | string |  |
| `data[].height` | number |  |
| `data[].id` | number |  |
| `data[].imageHash` | string |  |
| `data[].imageUrl` | string |  |
| `data[].name` | string |  |
| `data[].previewImage` | string |  |
| `data[].updatedAt` | string |  |
| `data[].width` | number |  |

## Native endpoint

Through the native Hyperise API, this operation is `GET /image-templates` (base URL `https://app.hyperise.io/api/v1/regular`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-image-templates.md) for the provider-specific parameters and requirements.

