# Oanda: Stream Rates

Streams live exchange rates from Oanda.

```
POST https://connect.mindcloud.co/v2/universal/apps/oanda/actions/stream-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oanda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oanda/actions/stream-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "base": "EUR",
    "ext": "json"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oanda/actions/stream-rates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "base": "EUR",
      "ext": "json"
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
| `ext` | string | yes | Response format. Default: `json`. |
| `quote` | string | no | Quote currency or comma-separated list. |
| `tenor` | string | no | Forward tenor or comma-separated list of tenors. |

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
| `meta` | object | Stream metadata when available. |
| `quotes` | array<object> | Streaming quote payload. |

## Native endpoint

Through the native Oanda API, this operation is `GET /v2/rates/stream.:ext` (base URL `https://exchange-rates-api.oanda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/stream-rates.md) for the provider-specific parameters and requirements.

