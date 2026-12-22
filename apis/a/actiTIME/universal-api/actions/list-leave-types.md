# actiTIME: List Leave Types

Retrieves a list of leave types from actiTIME.

```
POST https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-leave-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a actiTIME `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-leave-types/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-leave-types/run', {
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
| `archived` | boolean | no | Filter archived vs active leave types. |
| `balance` | string | no | Balance filter value. |
| `ids` | string | no | Comma-separated leave type ids to be returned. |
| `name` | string | no | Exact leave type name match, case-insensitive. |
| `sort` | string | no | Sorting tokens like +name or -name. |
| `words` | string | no | Return leave types containing all given words in the name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "balance": "string",
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the leave type is archived. |
| `balance` | string | Balance affected by this leave type. |
| `id` | number | Unique leave type identifier. |
| `name` | string | Leave type name. |

## Native endpoint

Through the native actiTIME API, this operation is `GET /leaveTypes` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-leave-types.md) for the provider-specific parameters and requirements.

