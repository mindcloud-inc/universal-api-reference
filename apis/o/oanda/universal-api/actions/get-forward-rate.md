# Oanda: Get Forward Rate

Retrieves forward rates from Oanda by tenor.

```
POST https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-forward-rate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oanda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-forward-rate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "base": "EUR",
    "ext": "json",
    "quote": "USD"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-forward-rate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "base": "EUR",
      "ext": "json",
      "quote": "USD"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `base` | string | yes | Base currency code. Default: `EUR`. |
| `ext` | string | yes | Response format. Default: `json`. |
| `quote` | string | yes | Quote currency code. Default: `USD`. |
| `source_date` | string | no | Historical source date. |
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
| `meta` | object | Request metadata and effective parameters. |
| `quotes` | array<object> | Forward quotes for requested tenors. |

## Native endpoint

Through the native Oanda API, this operation is `GET /v2/rates/forward.:ext` (base URL `https://exchange-rates-api.oanda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-forward-rate.md) for the provider-specific parameters and requirements.

