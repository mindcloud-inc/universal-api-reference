# Currencylayer: Get Timeframe Exchange Rates For Selected Currencies

Retrieves timeframe exchange rates for selected currencies from Currencylayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/get-timeframe-exchange-rates-for-selected-currencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Currencylayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/get-timeframe-exchange-rates-for-selected-currencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "string",
    "endDate": "string",
    "currencies": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currencylayer/actions/get-timeframe-exchange-rates-for-selected-currencies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "string",
      "endDate": "string",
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
| `startDate` | string | yes | Start date for the requested timeframe, in YYYY-MM-DD format. |
| `endDate` | string | yes | End date for the requested timeframe, in YYYY-MM-DD format. |
| `currencies` | string | yes | Comma-separated 3-letter currency codes to limit the returned rates. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Currencylayer API returns.

## Native endpoint

Through the native Currencylayer API, this operation is `GET /timeframe` (base URL `https://api.currencylayer.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-timeframe-exchange-rates-for-selected-currencies.md) for the provider-specific parameters and requirements.

