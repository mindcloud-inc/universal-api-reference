# Kladana: List Batches

Lists batches in your Kladana account.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-batches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-batches/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-batches/run', {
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
      "archived": true,
      "assortment": {},
      "code": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "externalCode": "string",
      "id": "string",
      "label": "string",
      "meta": {},
      "name": "Ava Chen",
      "shared": true,
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the batch is archived. |
| `assortment` | object | Related assortment item. |
| `code` | string | Internal code. |
| `created` | date | Creation timestamp. |
| `description` | string | Batch description. |
| `externalCode` | string | External code. |
| `id` | string | Batch UUID. |
| `label` | string | Batch label. |
| `meta` | object | Kladana metadata reference. |
| `name` | string | Batch name. |
| `shared` | boolean | Whether the batch is shared. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Kladana API, this operation is `GET /entity/consignment` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-batches.md) for the provider-specific parameters and requirements.

