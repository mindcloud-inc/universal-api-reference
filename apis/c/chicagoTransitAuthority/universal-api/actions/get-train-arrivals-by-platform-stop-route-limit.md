# Chicago Transit Authority: Get Train Arrivals by Platform Stop Route Limit

Retrieves limited train arrival predictions in Chicago Transit Authority by platform stop and route.

```
POST https://connect.mindcloud.co/v2/universal/apps/chicagoTransitAuthority/actions/get-train-arrivals-by-platform-stop-route-limit/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chicago Transit Authority `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chicagoTransitAuthority/actions/get-train-arrivals-by-platform-stop-route-limit/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chicagoTransitAuthority/actions/get-train-arrivals-by-platform-stop-route-limit/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Chicago Transit Authority API returns.

## Native endpoint

Through the native Chicago Transit Authority API, this operation is `GET /ttarrivals.aspx` (base URL `https://lapi.transitchicago.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-train-arrivals-by-platform-stop-route-limit.md) for the provider-specific parameters and requirements.

