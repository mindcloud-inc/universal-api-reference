# Brasil API: Get Exchange Rate

Retrieves a BRL exchange rate from Brasil API by currency and date.

```
POST https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-exchange-rate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brasil API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-exchange-rate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "moeda": "string",
    "data": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brasilAPI/actions/get-exchange-rate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "moeda": "string",
      "data": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `moeda` | string | yes | The target currency code to quote against BRL. |
| `data` | string | yes | The quote date in YYYY-MM-DD format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cotacoes": [
        {}
      ],
      "data": "string",
      "moeda": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cotacoes` | array<object> |  |
| `data` | string |  |
| `moeda` | string |  |

## Native endpoint

Through the native Brasil API API, this operation is `GET /cambio/v1/cotacao/{moeda}/{data}` (base URL `https://brasilapi.com.br/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-exchange-rate.md) for the provider-specific parameters and requirements.

