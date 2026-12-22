# CoinMarketCap: Get Latest Fear and Greed Index

Retrieves the latest fear and greed index from CoinMarketCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-latest-fear-and-greed-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinMarketCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-latest-fear-and-greed-index/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-latest-fear-and-greed-index/run', {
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
      "update_time": "2026-05-07T12:00:00.000Z",
      "value": 1,
      "value_classification": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `update_time` | date |  |
| `value` | number |  |
| `value_classification` | string |  |

## Native endpoint

Through the native CoinMarketCap API, this operation is `GET /v3/fear-and-greed/latest` (base URL `https://pro-api.coinmarketcap.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-fear-and-greed-index.md) for the provider-specific parameters and requirements.

