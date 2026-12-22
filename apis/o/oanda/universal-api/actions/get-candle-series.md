# Oanda: Get Candle Series

Retrieves daily candle rates from Oanda over a time range.

```
POST https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-candle-series/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oanda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-candle-series/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "base": "EUR",
    "end_time": "2025-04-10T13:00:00+00:00",
    "ext": "json",
    "start_time": "2025-04-10T12:00:00+00:00"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-candle-series/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "base": "EUR",
      "end_time": "2025-04-10T13:00:00+00:00",
      "ext": "json",
      "start_time": "2025-04-10T12:00:00+00:00"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `base` | string | yes | Base currency or comma-separated list. Default: `EUR`. |
| `data_set` | string | no | Dataset code. |
| `decimal_places` | string | no | Decimal precision or all. |
| `end_time` | string | yes | ISO 8601 end timestamp on a 15-minute boundary. Default: `2025-04-10T13:00:00+00:00`. |
| `ext` | string | yes | Response format. Default: `json`. |
| `fields` | string | no | Comma-separated response fields. |
| `interbank` | string | no | Interbank pricing multiplier. |
| `quote` | string | no | Quote currency or comma-separated list. |
| `source_date` | string | no | Historical source date. |
| `start_time` | string | yes | ISO 8601 start timestamp on a 15-minute boundary. Default: `2025-04-10T12:00:00+00:00`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {},
      "quotes": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object | Request metadata and effective parameters. |
| `quotes` | array<object> | Series of candle quotes. |

## Native endpoint

Through the native Oanda API, this operation is `GET /v2/rates/candles.:ext` (base URL `https://exchange-rates-api.oanda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-candle-series.md) for the provider-specific parameters and requirements.

