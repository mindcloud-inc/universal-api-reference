# Matterport: Get Model Geo Coordinates

Retrieves geo coordinates for a Matterport model.

```
POST https://connect.mindcloud.co/v2/universal/apps/matterport/actions/get-model-geo-coordinates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Matterport `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/matterport/actions/get-model-geo-coordinates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "abc123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/matterport/actions/get-model-geo-coordinates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "abc123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes | Matterport model ID. Example: `abc123`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no | GraphQL query for model geo coordinates. Default: `query GetModelGeoCoordinates($modelId: ID!) { model(id: $modelId) { id geocoordinates { latitude longitude altitude source } } }`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "model": {
        "geocoordinates": {
          "latitude": 1,
          "longitude": 1
        },
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `model` | object | Matterport model containing geocoordinates. |
| `model.geocoordinates` | object | Geo coordinates when enabled for the account. |
| `model.geocoordinates.latitude` | number | Latitude. |
| `model.geocoordinates.longitude` | number | Longitude. |
| `model.id` | string | Matterport model ID. |

## Native endpoint

Through the native Matterport API, this operation is `POST api/models/graph` (base URL `https://api.matterport.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-model-geo-coordinates.md) for the provider-specific parameters and requirements.

