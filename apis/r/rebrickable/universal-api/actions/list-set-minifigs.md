# Rebrickable: List Set Minifigs

Retrieves minifigs for a LEGO set in Rebrickable.

```
POST https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-set-minifigs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rebrickable `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-set-minifigs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rebrickable/actions/list-set-minifigs/run', {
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
      "id": 1,
      "quantity": 1,
      "set_img_url": "https://example.com",
      "set_name": "Ava Chen",
      "set_num": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `quantity` | number |  |
| `set_img_url` | string |  |
| `set_name` | string |  |
| `set_num` | string |  |

## Native endpoint

Through the native Rebrickable API, this operation is `GET /lego/sets/:set_num/minifigs/` (base URL `https://rebrickable.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-set-minifigs.md) for the provider-specific parameters and requirements.

