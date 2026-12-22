# Currencylayer: Get Historical Exchange Rates For Selected Currencies

Retrieves historical exchange rates for selected currencies from Currencylayer on a date.

```
POST https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/get-historical-exchange-rates-for-selected-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Currencylayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/get-historical-exchange-rates-for-selected-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "date": "string",
    "currencies": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/get-historical-exchange-rates-for-selected-currencies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "date": "string",
      "currencies": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `date` | string | yes | Date to retrieve historical rates for, in YYYY-MM-DD format. |
| `currencies` | string | yes | Comma-separated 3-letter currency codes to limit the returned rates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "historical": true,
      "privacy": "string",
      "quotes": {
        "usdeur": 1,
        "usdgbp": 1
      },
      "source": "string",
      "success": true,
      "terms": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `historical` | boolean |  |
| `privacy` | string |  |
| `quotes.usdeur` | number |  |
| `quotes.usdgbp` | number |  |
| `source` | string |  |
| `success` | boolean |  |
| `terms` | string |  |
| `timestamp` | number |  |

## Native endpoint

Through the native Currencylayer API, this operation is `GET /historical` (base URL `https://api.currencylayer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-historical-exchange-rates-for-selected-currencies.md) for the provider-specific parameters and requirements.

