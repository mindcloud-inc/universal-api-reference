# Geral: List Collected Data

Retrieves collected data from Geral.

```
POST https://connect.mindcloud.co/v2/universal/apps/geral/actions/list-collected-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geral `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geral/actions/list-collected-data/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geral/actions/list-collected-data/run', {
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
      "biolink_block_id": 1,
      "data": {},
      "datetime": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "link_id": 1,
      "project_id": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `biolink_block_id` | number | Biolink block ID. |
| `data` | object | Collected data payload. |
| `datetime` | date | Creation timestamp. |
| `id` | number | Collected data ID. |
| `link_id` | number | Link ID. |
| `project_id` | number | Project ID. |
| `type` | string | Collected data type. |

## Native endpoint

Through the native Geral API, this operation is `GET /data/` (base URL `https://ger.al/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-collected-data.md) for the provider-specific parameters and requirements.

