# Oanda: Get Supported Forwards

Retrieves supported forward tenors from Oanda.

```
POST https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-supported-forwards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Oanda `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-supported-forwards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ext": "json"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oanda/actions/get-supported-forwards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `base` | string | no | Base currency or comma-separated list. |
| `data_set` | string | no | Dataset code. |
| `ext` | string | yes | Response format. Default: `json`. |
| `quote` | string | no | Quote currency or comma-separated list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "supported_forwards": [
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
| `supported_forwards` | array<object> | Supported forward tenors per currency pair. |

## Native endpoint

Through the native Oanda API, this operation is `GET /v2/supported_forwards.:ext` (base URL `https://exchange-rates-api.oanda.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-supported-forwards.md) for the provider-specific parameters and requirements.

