# Intervals.icu: Get Athlete Power vs Heart Rate Curve

Retrieves power versus heart rate curves from Intervals.icu.

```
POST https://connect.mindcloud.co/v2/universal/apps/intervalsicu/actions/get-athlete-power-vs-heart-rate-curve/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intervals.icu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intervalsicu/actions/get-athlete-power-vs-heart-rate-curve/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intervalsicu/actions/get-athlete-power-vs-heart-rate-curve/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Intervals.icu API returns.

## Native endpoint

Through the native Intervals.icu API, this operation is `GET /api/v1/athlete/:id/power-hr-curve` (base URL `https://intervals.icu`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-athlete-power-vs-heart-rate-curve.md) for the provider-specific parameters and requirements.

