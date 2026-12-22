# Alpha Vantage: Get Forex Daily

Retrieves forex daily data from Alpha Vantage.

```
POST https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-forex-daily/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Alpha Vantage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-forex-daily/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from_symbol": "string",
    "to_symbol": "string",
    "fromSymbol": "e.g. EUR",
    "toSymbol": "e.g. USD"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/alphaVantage/actions/get-forex-daily/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from_symbol": "string",
      "to_symbol": "string",
      "fromSymbol": "e.g. EUR",
      "toSymbol": "e.g. USD"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from_symbol` | string | yes | Query parameter $key for FX_DAILY. |
| `outputsize` | string | no | Query parameter $key for FX_DAILY. |
| `to_symbol` | string | yes | Query parameter $key for FX_DAILY. |
| `fromSymbol` | string | yes | Base currency symbol. Example: `e.g. EUR`. |
| `toSymbol` | string | yes | Quote currency symbol. Example: `e.g. USD`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Information": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Information` | string |  |

## Native endpoint

Through the native Alpha Vantage API, this operation is `GET /query` (base URL `https://www.alphavantage.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-forex-daily.md) for the provider-specific parameters and requirements.

