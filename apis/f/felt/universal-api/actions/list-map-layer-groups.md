# Felt: List Map Layer Groups

Retrieves map layer groups from Felt.

```
POST https://connect.mindcloud.co/v2/universal/apps/felt/actions/list-map-layer-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Felt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/felt/actions/list-map-layer-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mapId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/felt/actions/list-map-layer-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mapId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "caption": "string",
      "id": "string",
      "layers": [
        {}
      ],
      "legend_visibility": "string",
      "links": {},
      "name": "Ava Chen",
      "ordering_key": 1,
      "type": "string",
      "visibility_interaction": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `caption` | string |  |
| `id` | string |  |
| `layers` | array<object> |  |
| `legend_visibility` | string |  |
| `links` | object |  |
| `name` | string |  |
| `ordering_key` | number |  |
| `type` | string |  |
| `visibility_interaction` | string |  |

## Native endpoint

Through the native Felt API, this operation is `GET /maps/:mapId/layer_groups` (base URL `https://felt.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-map-layer-groups.md) for the provider-specific parameters and requirements.

