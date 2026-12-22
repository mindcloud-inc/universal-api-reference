# Topia: List Dropped Assets by Scene Drop ID

Retrieves dropped assets in Topia by scene drop ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-dropped-assets-by-scene-drop-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Topia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-dropped-assets-by-scene-drop-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlSlug": "https://example.com",
    "sceneDropId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-dropped-assets-by-scene-drop-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlSlug": "https://example.com",
      "sceneDropId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `urlSlug` | string | yes | Topia world URL slug. |
| `sceneDropId` | string | yes | Identifier for the scene drop. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assetId": "string",
      "assetName": "Ava Chen",
      "assetScale": 1,
      "bottomLayerURL": "https://example.com",
      "clickType": "string",
      "id": "string",
      "mediaLink": "https://example.com",
      "position": {},
      "specialType": "string",
      "topLayerURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assetId` | string |  |
| `assetName` | string |  |
| `assetScale` | number |  |
| `bottomLayerURL` | string |  |
| `clickType` | string |  |
| `id` | string |  |
| `mediaLink` | string |  |
| `position` | object |  |
| `specialType` | string |  |
| `topLayerURL` | string |  |

## Native endpoint

Through the native Topia API, this operation is `GET /v1/world/:urlSlug/assets-with-scene-drop-id/:sceneDropId` (base URL `https://api.topia.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dropped-assets-by-scene-drop-id.md) for the provider-specific parameters and requirements.

