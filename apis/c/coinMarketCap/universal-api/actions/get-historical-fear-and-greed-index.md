# CoinMarketCap: Get Historical Fear and Greed Index

Retrieves historical fear and greed index values from CoinMarketCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-historical-fear-and-greed-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinMarketCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-historical-fear-and-greed-index/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinMarketCap/actions/get-historical-fear-and-greed-index/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | string | no | Number of historical fear and greed records to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "timestamp": "string",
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
| `timestamp` | string |  |
| `value` | number |  |
| `value_classification` | string |  |

## Native endpoint

Through the native CoinMarketCap API, this operation is `GET /v3/fear-and-greed/historical` (base URL `https://pro-api.coinmarketcap.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-historical-fear-and-greed-index.md) for the provider-specific parameters and requirements.

