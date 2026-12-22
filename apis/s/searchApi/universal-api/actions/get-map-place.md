# SearchApi: Get Map Place



```
POST https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/get-map-place/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SearchApi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/get-map-place/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "placeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/get-map-place/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "placeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `placeId` | string | yes | Google Maps place ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "admissions": [
        {}
      ],
      "atThisPlace": {},
      "experiences": [
        {}
      ],
      "peopleAlsoSearchFor": [
        {}
      ],
      "placeResult": {},
      "searchMetadata": {},
      "searchParameters": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admissions` | array<object> |  |
| `atThisPlace` | object |  |
| `experiences` | array<object> |  |
| `peopleAlsoSearchFor` | array<object> |  |
| `placeResult` | object |  |
| `searchMetadata` | object |  |
| `searchParameters` | object |  |

## Native endpoint

Through the native SearchApi API, this operation is `GET /search` (base URL `https://www.searchapi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-map-place.md) for the provider-specific parameters and requirements.

