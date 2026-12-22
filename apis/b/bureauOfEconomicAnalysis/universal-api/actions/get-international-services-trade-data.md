# Bureau of Economic Analysis: Get International Services Trade Data

Retrieves international services trade data from the Bureau of Economic Analysis.

```
POST https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-international-services-trade-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bureau of Economic Analysis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-international-services-trade-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bureauOfEconomicAnalysis/actions/get-international-services-trade-data/run', {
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
      "BEAAPI": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BEAAPI` | object | BEA API response envelope containing Request and Results. |

## Native endpoint

Through the native Bureau of Economic Analysis API, this operation is `GET /data` (base URL `https://apps.bea.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-international-services-trade-data.md) for the provider-specific parameters and requirements.

