# Nozbe Personal: List Tag Assignments

Retrieves accessible tag assignments from Nozbe Personal.

```
POST https://connect.mindcloud.co/v2/universal/apps/nozbePersonal/actions/list-tag-assignments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nozbe Personal `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nozbePersonal/actions/list-tag-assignments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nozbePersonal/actions/list-tag-assignments/run', {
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
| `taskId` | string | no | Return assignments for this task. Example: `L2TZ05o6wV41fjMe`. |
| `tagId` | string | no | Return assignments for this tag. Example: `L2TZ05o6wV41fjMe`. |
| `fields` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "tagId": "string",
      "taskId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `tagId` | string |  |
| `taskId` | string |  |

## Native endpoint

Through the native Nozbe Personal API, this operation is `GET /tag_assignments` (base URL `https://api4.nozbe.com/v1/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tag-assignments.md) for the provider-specific parameters and requirements.

