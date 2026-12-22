# Rebrickable: List Set Parts

Retrieves parts for a LEGO set in Rebrickable.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-set-parts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrickable `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-set-parts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "setNum": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-set-parts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "setNum": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `setNum` | string | yes | Rebrickable set number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": {},
      "id": 1,
      "inv_part_id": 1,
      "is_spare": true,
      "part": {},
      "quantity": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | object |  |
| `id` | number |  |
| `inv_part_id` | number |  |
| `is_spare` | boolean |  |
| `part` | object |  |
| `quantity` | number |  |

## Native endpoint

Through the native Rebrickable API, this operation is `GET /lego/sets/:set_num/parts/` (base URL `https://rebrickable.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-set-parts.md) for the provider-specific parameters and requirements.

