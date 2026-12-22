# condoo: List Goals

Retrieves goals from condoo.

```
POST https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-goals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a condoo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-goals/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/condoo/actions/list-goals/run', {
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
| `search` | string | no | Optional search string. |
| `searchBy` | string | no | Optional search field. Allowed values: name, path, key. |
| `type` | string | no | Optional goal type. Allowed values: pageview, custom. |
| `websiteId` | number | no | Optional website ID selector. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "datetime": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "key": "string",
      "last_datetime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "path": "string",
      "type": "string",
      "user_id": 1,
      "website_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `datetime` | date |  |
| `id` | number |  |
| `key` | string |  |
| `last_datetime` | date |  |
| `name` | string |  |
| `path` | string |  |
| `type` | string |  |
| `user_id` | number |  |
| `website_id` | number |  |

## Native endpoint

Through the native condoo API, this operation is `GET /goals/` (base URL `https://trk.condoo.systems/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-goals.md) for the provider-specific parameters and requirements.

