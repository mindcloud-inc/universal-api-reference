# Salesflare: List Users



```
POST https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesflare `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesflare/actions/list-users/run', {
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
| `limit` | number | no | Maximum number of users to return. |
| `orderBy` | string | no | Sort expression such as name desc. |
| `search` | string | no | Free-text search across users. |
| `offset` | number | no | Number of users to skip before returning results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationDate": "2026-05-07T12:00:00.000Z",
      "disabled": true,
      "domain": "string",
      "email": "ava@example.com",
      "id": 1,
      "modificationDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "team": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | date |  |
| `disabled` | boolean |  |
| `domain` | string |  |
| `email` | string |  |
| `id` | number |  |
| `modificationDate` | date |  |
| `name` | string |  |
| `team` | object |  |

## Native endpoint

Through the native Salesflare API, this operation is `GET users` (base URL `https://api.salesflare.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

