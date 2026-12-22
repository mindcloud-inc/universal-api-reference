# Billingo: List Partners

Retrieves partner records from your Billingo account.

```
POST https://connect.mindcloud.co/v2/universal/apps/billingo/actions/list-partners/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billingo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billingo/actions/list-partners/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billingo/actions/list-partners/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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

Through the native Billingo API, this operation is `GET /partners` (base URL `https://api.billingo.hu/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-partners.md) for the provider-specific parameters and requirements.

