# Vaisala Xweather: List Places Within Area

Retrieves places within an area from Vaisala Xweather API.

```
POST https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/list-places-within-area/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vaisala Xweather `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/list-places-within-area/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "p": "47.6062,-122.3321"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vaisalaXweatherAPI/actions/list-places-within-area/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "p": "47.6062,-122.3321"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `p` | string | yes | Circle center, bounding box, or polygon defining the search area. Example: `47.6062,-122.3321`. |
| `radius` | string | no | Radius used with center-point within searches. Example: `25mi`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "loc": {},
      "place": {},
      "profile": {},
      "relativeTo": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `loc` | object |  |
| `place` | object |  |
| `profile` | object |  |
| `relativeTo` | object |  |

## Native endpoint

Through the native Vaisala Xweather API, this operation is `GET /places/within` (base URL `https://data.api.xweather.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-places-within-area.md) for the provider-specific parameters and requirements.

