# Pling: List Content By Category

Retrieves public content from Pling by category.

```
POST https://connect.mindcloud.co/v2/universal/apps/pling/actions/list-content-by-category/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pling `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pling/actions/list-content-by-category/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categories": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pling/actions/list-content-by-category/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categories": "string"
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
| `categories` | string | yes | One or more Pling category IDs accepted by the OCS content endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changed": "2026-05-07T12:00:00.000Z",
      "created": "2026-05-07T12:00:00.000Z",
      "detailpage": "string",
      "downloads": 1,
      "id": "string",
      "name": "Ava Chen",
      "personid": "string",
      "score": 1,
      "summary": "string",
      "typename": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changed` | date | Last update timestamp. |
| `created` | date | Creation timestamp. |
| `detailpage` | string | Pling detail page URL. |
| `downloads` | number | Download count. |
| `id` | string | Content identifier. |
| `name` | string | Content title. |
| `personid` | string | Publishing username. |
| `score` | number | Provider score. |
| `summary` | string | Short content summary. |
| `typename` | string | Content type display name. |

## Native endpoint

Through the native Pling API, this operation is `GET /content/data` (base URL `https://api.pling.com/ocs/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-content-by-category.md) for the provider-specific parameters and requirements.

