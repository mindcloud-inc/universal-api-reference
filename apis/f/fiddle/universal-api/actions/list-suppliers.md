# Fiddle: List Suppliers

Retrieves supplier records from the Fiddle account.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-suppliers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiddle `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-suppliers/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/list-suppliers/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Page number |
| `size` | number | no | Page size |
| `query` | string | no | Supplier search query |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<string> | no | Supplier IDs |
| `sortBy` | string | no | Sort field |
| `sortDirection` | string | no | Sort direction |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {
        "count": 1,
        "from": 1,
        "lastPage": 1,
        "page": 1,
        "query": "string",
        "size": 1,
        "sortBy": "string",
        "sortDirection": "string",
        "to": 1,
        "total": 1
      },
      "suppliers": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "id": "string",
          "name": "Ava Chen",
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object |  |
| `meta.count` | number |  |
| `meta.from` | number |  |
| `meta.lastPage` | number |  |
| `meta.page` | number |  |
| `meta.query` | string |  |
| `meta.size` | number |  |
| `meta.sortBy` | string |  |
| `meta.sortDirection` | string |  |
| `meta.to` | number |  |
| `meta.total` | number |  |
| `suppliers` | array<object> |  |
| `suppliers[].createdAt` | date |  |
| `suppliers[].id` | string |  |
| `suppliers[].name` | string |  |
| `suppliers[].updatedAt` | date |  |

## Native endpoint

Through the native Fiddle API, this operation is `GET /suppliers` (base URL `https://fiddle.io/rest/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-suppliers.md) for the provider-specific parameters and requirements.

