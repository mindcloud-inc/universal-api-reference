# Finnhub: Get Forex Rates

Retrieves forex rates from Finnhub.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-forex-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnhub `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-forex-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnhub/actions/get-forex-rates/run', {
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
| `base` | string | no | Optional base currency, such as USD. Example: `e.g. USD`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | no | Exchange-rate date in YYYY-MM-DD format. Example: `2026-04-14`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "base": "string",
      "quote": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `base` | string |  |
| `quote` | object | Map of currency code to exchange rate. |

## Native endpoint

Through the native Finnhub API, this operation is `GET /forex/rates` (base URL `https://finnhub.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-forex-rates.md) for the provider-specific parameters and requirements.

