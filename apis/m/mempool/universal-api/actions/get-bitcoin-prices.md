# Mempool: Get Bitcoin Prices

Retrieves Bitcoin price data from Mempool.

```
POST https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-bitcoin-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mempool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-bitcoin-prices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mempool/actions/get-bitcoin-prices/run', {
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
      "AUD": 1,
      "CAD": 1,
      "CHF": 1,
      "EUR": 1,
      "GBP": 1,
      "JPY": 1,
      "time": 1,
      "USD": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `AUD` | number |  |
| `CAD` | number |  |
| `CHF` | number |  |
| `EUR` | number |  |
| `GBP` | number |  |
| `JPY` | number |  |
| `time` | number |  |
| `USD` | number |  |

## Native endpoint

Through the native Mempool API, this operation is `GET /v1/prices` (base URL `https://mempool.space/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bitcoin-prices.md) for the provider-specific parameters and requirements.

