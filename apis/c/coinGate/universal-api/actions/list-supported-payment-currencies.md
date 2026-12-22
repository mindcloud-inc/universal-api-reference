# CoinGate: List Supported Payment Currencies

Retrieves supported payment currencies from CoinGate.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-supported-payment-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinGate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-supported-payment-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-supported-payment-currencies/run', {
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
      "currencies": [
        {
          "id": 1,
          "kind": "string",
          "native": true,
          "symbol": "string",
          "title": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currencies[].id` | number |  |
| `currencies[].kind` | string |  |
| `currencies[].native` | boolean |  |
| `currencies[].symbol` | string |  |
| `currencies[].title` | string |  |

## Native endpoint

Through the native CoinGate API, this operation is `GET /currencies` (base URL `https://api.coingate.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-payment-currencies.md) for the provider-specific parameters and requirements.

