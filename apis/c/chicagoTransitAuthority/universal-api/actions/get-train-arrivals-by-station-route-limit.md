# Chicago Transit Authority: Get Train Arrivals by Station Route Limit

Retrieves limited train arrival predictions in Chicago Transit Authority by station and route.

```
POST https://connect.mindcloud.co/v2/universal/apps/chicagoTransitAuthority/actions/get-train-arrivals-by-station-route-limit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chicago Transit Authority `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chicagoTransitAuthority/actions/get-train-arrivals-by-station-route-limit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mapId": "string",
    "route": "0",
    "max": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chicagoTransitAuthority/actions/get-train-arrivals-by-station-route-limit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mapId": "string",
      "route": "0",
      "max": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mapId` | string | yes | CTA station map ID, such as 40380 for Clark/Lake. |
| `route` | list | yes | CTA rail route code. One of: `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`. |
| `max` | number | yes | Maximum number of arrivals to return. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Chicago Transit Authority API returns.

## Native endpoint

Through the native Chicago Transit Authority API, this operation is `GET /ttarrivals.aspx` (base URL `https://lapi.transitchicago.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-train-arrivals-by-station-route-limit.md) for the provider-specific parameters and requirements.

