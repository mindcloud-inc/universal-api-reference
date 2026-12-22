# Particle: Get SIM Data Usage



```
POST https://connect.mindcloud.co/v2/universal/apps/particle/actions/get-sim-data-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Particle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/particle/actions/get-sim-data-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/particle/actions/get-sim-data-usage/run', {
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

```json
{
  "success": true,
  "data": [
    {
      "usageByDay": [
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
| `usageByDay` | array<object> |  |

## Native endpoint

Through the native Particle API, this operation is `GET /v1/sims/:iccid/data_usage` (base URL `https://api.particle.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sim-data-usage.md) for the provider-specific parameters and requirements.

