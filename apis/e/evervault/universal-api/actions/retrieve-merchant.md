# Evervault: Retrieve Merchant

Retrieves a merchant from Evervault.

```
POST https://connect.mindcloud.co/v2/universal/apps/evervault/actions/retrieve-merchant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Evervault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/evervault/actions/retrieve-merchant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/evervault/actions/retrieve-merchant/run', {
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
      "applePay": {},
      "business": {},
      "categoryCode": "string",
      "createdAt": 1,
      "id": "string",
      "name": "Ava Chen",
      "networkTokens": {},
      "updatedAt": 1,
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applePay` | object |  |
| `business` | object |  |
| `categoryCode` | string |  |
| `createdAt` | number |  |
| `id` | string |  |
| `name` | string |  |
| `networkTokens` | object |  |
| `updatedAt` | number |  |
| `website` | string |  |

## Native endpoint

Through the native Evervault API, this operation is `GET /payments/merchants/{merchant_id}` (base URL `https://api.evervault.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-merchant.md) for the provider-specific parameters and requirements.

