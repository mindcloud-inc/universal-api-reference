# OPN: Get Capability

Retrieves account capability details from OPN.

```
POST https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-capability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OPN `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-capability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oPN/actions/get-capability/run', {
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
      "banks": [
        "string"
      ],
      "country": "string",
      "limits": {},
      "location": "string",
      "object": "string",
      "payment_methods": [
        {}
      ],
      "tokenization_methods": [
        "string"
      ],
      "zero_interest_installments": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `banks` | array<string> |  |
| `country` | string |  |
| `limits` | object |  |
| `location` | string |  |
| `object` | string |  |
| `payment_methods` | array<object> |  |
| `tokenization_methods` | array<string> |  |
| `zero_interest_installments` | boolean |  |

## Native endpoint

Through the native OPN API, this operation is `GET /capability` (base URL `https://api.omise.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-capability.md) for the provider-specific parameters and requirements.

