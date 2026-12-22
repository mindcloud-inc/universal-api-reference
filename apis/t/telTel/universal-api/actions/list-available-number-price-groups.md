# TelTel: List Available Number Price Groups

Retrieves available phone number price groups from TelTel.

```
POST https://connect.mindcloud.co/v2/universal/apps/telTel/actions/list-available-number-price-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TelTel `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/telTel/actions/list-available-number-price-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/telTel/actions/list-available-number-price-groups/run', {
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
      "id": 1,
      "monthlyPrice": 1,
      "name": "Ava Chen",
      "price": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `monthlyPrice` | number |  |
| `name` | string |  |
| `price` | number |  |

## Native endpoint

Through the native TelTel API, this operation is `GET /dids/new-numbers/countries/{id}/price-groups` (base URL `https://api.teltel.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-available-number-price-groups.md) for the provider-specific parameters and requirements.

