# Evervault: Card Insights

Retrieves payment card insights from Evervault.

```
POST https://connect.mindcloud.co/v2/universal/apps/evervault/actions/card-insights/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evervault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/card-insights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/card-insights/run', {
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
      "address": {},
      "bin": {},
      "capabilities": {},
      "cardholder": {},
      "createdAt": 1,
      "cvv": {},
      "fees": {},
      "fingerprint": "string",
      "id": "string",
      "paymentAccountReference": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `bin` | object |  |
| `capabilities` | object |  |
| `cardholder` | object |  |
| `createdAt` | number |  |
| `cvv` | object |  |
| `fees` | object |  |
| `fingerprint` | string |  |
| `id` | string |  |
| `paymentAccountReference` | string |  |

## Native endpoint

Through the native Evervault API, this operation is `POST /insights/cards` (base URL `https://api.evervault.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/card-insights.md) for the provider-specific parameters and requirements.

