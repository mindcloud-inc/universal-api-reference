# Raklet: List Posts



```
POST https://connect.mindcloud.co/v2/universal/apps/raklet/actions/list-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raklet `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raklet/actions/list-posts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raklet/actions/list-posts/run', {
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
| `searchText` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Data": [
        {}
      ],
      "Paging": {
        "Offset": 1,
        "PageSize": 1,
        "ShowingRowCount": 1,
        "TotalRowCount": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Data` | array<object> |  |
| `Paging.Offset` | number |  |
| `Paging.PageSize` | number |  |
| `Paging.ShowingRowCount` | number |  |
| `Paging.TotalRowCount` | number |  |

## Native endpoint

Through the native Raklet API, this operation is `GET /organisations/:organisationId/posts` (base URL `https://api.raklet.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-posts.md) for the provider-specific parameters and requirements.

