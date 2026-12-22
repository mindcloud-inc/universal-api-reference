# CoinGate: List Supported Deposit Currencies

Retrieves supported deposit currencies and platforms from CoinGate.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-supported-deposit-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinGate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-supported-deposit-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-supported-deposit-currencies/run', {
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
          "enabled": true,
          "id": 1,
          "kind": "string",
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
| `currencies[].enabled` | boolean |  |
| `currencies[].id` | number |  |
| `currencies[].kind` | string |  |
| `currencies[].symbol` | string |  |
| `currencies[].title` | string |  |

## Native endpoint

Through the native CoinGate API, this operation is `GET /deposits/supported-currencies` (base URL `https://api.coingate.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-deposit-currencies.md) for the provider-specific parameters and requirements.

