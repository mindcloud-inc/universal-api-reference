# Invision Community: List CMS Records



```
POST https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/list-cms-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invision Community `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/list-cms-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "database_id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invisionCommunity/actions/list-cms-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "database_id": 1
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
| `database_id` | number | yes | Database identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "id": 1,
      "page": 1,
      "perPage": 1,
      "results": [
        {}
      ],
      "title": "string",
      "totalPages": 1,
      "totalResults": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string |  |
| `id` | number |  |
| `page` | number |  |
| `perPage` | number |  |
| `results` | array<object> |  |
| `title` | string |  |
| `totalPages` | number |  |
| `totalResults` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Invision Community API, this operation is `GET /cms/records/:database_id` (base URL `{{credentials.communityBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-cms-records.md) for the provider-specific parameters and requirements.

