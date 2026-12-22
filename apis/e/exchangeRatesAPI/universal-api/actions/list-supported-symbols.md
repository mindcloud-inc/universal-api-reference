# Exchange Rates API: List Supported Symbols

Retrieves supported currency symbols from Exchange Rates API.

```
POST https://connect.mindcloud.co/v2/universal/apps/exchangeRatesAPI/actions/list-supported-symbols/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Exchange Rates API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/exchangeRatesAPI/actions/list-supported-symbols/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/exchangeRatesAPI/actions/list-supported-symbols/run', {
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
      "success": true,
      "symbols": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the symbols request succeeded. |
| `symbols` | object | Map of supported three-letter currency codes to currency names. |

## Native endpoint

Through the native Exchange Rates API API, this operation is `GET symbols` (base URL `https://api.exchangeratesapi.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-supported-symbols.md) for the provider-specific parameters and requirements.

