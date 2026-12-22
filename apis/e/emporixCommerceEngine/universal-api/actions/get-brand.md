# Emporix Commerce Engine: Get Brand

Retrieves a brand from Emporix Commerce Engine.

```
POST https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-brand/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Emporix Commerce Engine `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-brand/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "brandId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emporixCommerceEngine/actions/get-brand/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "brandId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `brandId` | string | yes | The unique ID of the brand to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cloudinaryUrl": "https://example.com",
      "description": "string",
      "id": "string",
      "image": "string",
      "localizedDescription": {},
      "localizedName": {},
      "mediaId": "string",
      "metadata": {},
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cloudinaryUrl` | string |  |
| `description` | string |  |
| `id` | string |  |
| `image` | string |  |
| `localizedDescription` | object |  |
| `localizedName` | object |  |
| `mediaId` | string |  |
| `metadata` | object |  |
| `name` | string |  |

## Native endpoint

Through the native Emporix Commerce Engine API, this operation is `GET /brand/brands/:brandId` (base URL `https://api.emporix.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-brand.md) for the provider-specific parameters and requirements.

