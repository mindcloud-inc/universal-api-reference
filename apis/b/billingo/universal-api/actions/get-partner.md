# Billingo: Get Partner



```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-partner/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-partner/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/get-partner/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Billingo partner ID from the path. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "emails": [
        "ava@example.com"
      ],
      "iban": "string",
      "id": 1,
      "name": "Ava Chen",
      "phone": "string",
      "swift": "string",
      "taxcode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `emails` | array<string> |  |
| `iban` | string |  |
| `id` | number |  |
| `name` | string |  |
| `phone` | string |  |
| `swift` | string |  |
| `taxcode` | string |  |

## Native endpoint

Through the native Billingo API, this operation is `GET /partners/:id` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-partner.md) for the provider-specific parameters and requirements.

