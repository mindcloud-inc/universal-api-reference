# Felt: Get Map Layer

Retrieves a map layer from Felt.

```
POST https://connect.mindcloud.co/v2/universal/apps/felt/actions/get-map-layer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Felt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/felt/actions/get-map-layer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mapId": "string",
    "layerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/felt/actions/get-map-layer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mapId": "string",
      "layerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mapId` | string | yes | The Felt map ID. |
| `layerId` | string | yes | The Felt layer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": [
        {}
      ],
      "caption": "string",
      "geometry_type": "string",
      "hide_from_legend": true,
      "id": "string",
      "links": {},
      "metadata": {},
      "name": "Ava Chen",
      "progress": 1,
      "refresh_period": "string",
      "status": "string",
      "style": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | array<object> |  |
| `caption` | string |  |
| `geometry_type` | string |  |
| `hide_from_legend` | boolean |  |
| `id` | string |  |
| `links` | object |  |
| `metadata` | object |  |
| `name` | string |  |
| `progress` | number |  |
| `refresh_period` | string |  |
| `status` | string |  |
| `style` | object |  |
| `type` | string |  |

## Native endpoint

Through the native Felt API, this operation is `GET /maps/:mapId/layers/:layerId` (base URL `https://felt.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-map-layer.md) for the provider-specific parameters and requirements.

