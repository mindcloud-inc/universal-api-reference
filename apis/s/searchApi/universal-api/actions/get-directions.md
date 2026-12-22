# SearchApi: Get Directions



```
POST https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/get-directions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SearchApi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/get-directions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string",
    "to": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/get-directions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": "string",
      "to": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | string | yes | Departure location. |
| `to` | string | yes | Arrival location. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "directions": [
        {}
      ],
      "placesInfo": [
        {}
      ],
      "searchMetadata": {},
      "searchParameters": {},
      "travelModes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `directions` | array<object> |  |
| `placesInfo` | array<object> |  |
| `searchMetadata` | object |  |
| `searchParameters` | object |  |
| `travelModes` | array<object> |  |

## Native endpoint

Through the native SearchApi API, this operation is `GET /search` (base URL `https://www.searchapi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-directions.md) for the provider-specific parameters and requirements.

