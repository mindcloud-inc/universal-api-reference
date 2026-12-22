# Rebrickable: List Colors

Retrieves LEGO color records from Rebrickable.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-colors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrickable `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-colors/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-colors/run', {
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
      "external_ids": {},
      "id": 1,
      "is_trans": true,
      "name": "Ava Chen",
      "rgb": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `external_ids` | object |  |
| `id` | number |  |
| `is_trans` | boolean |  |
| `name` | string |  |
| `rgb` | string |  |

## Native endpoint

Through the native Rebrickable API, this operation is `GET /lego/colors/` (base URL `https://rebrickable.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-colors.md) for the provider-specific parameters and requirements.

