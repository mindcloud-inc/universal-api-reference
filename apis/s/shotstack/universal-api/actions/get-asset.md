# Shotstack: Get Asset



```
POST https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shotstack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-asset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shotstack/actions/get-asset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Shotstack asset ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "attributes": {
          "filename": "Ava Chen",
          "id": "string",
          "renderId": "string",
          "status": "string",
          "url": "https://example.com"
        },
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
| `data.attributes.filename` | string | Asset filename. |
| `data.attributes.id` | string | Asset identifier. |
| `data.attributes.renderId` | string | Render identifier associated with the asset. |
| `data.attributes.status` | string | Current asset status. |
| `data.attributes.url` | string | Served asset URL. |
| `data.type` | string | Resource type for the asset. |

## Native endpoint

Through the native Shotstack API, this operation is `GET /serve/v1/assets/:id` (base URL `https://api.shotstack.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-asset.md) for the provider-specific parameters and requirements.

