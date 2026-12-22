# Toodledo: List Deleted Tasks

Retrieves deleted tasks from Toodledo.

```
POST https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-deleted-tasks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Toodledo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-deleted-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/toodledo/actions/list-deleted-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `after` | number | no | Return only tasks deleted after this GMT Unix timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "stamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number | Deleted task ID. |
| `stamp` | number | Deletion timestamp. |

## Native endpoint

Through the native Toodledo API, this operation is `GET /tasks/deleted.php` (base URL `https://api.toodledo.com/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-deleted-tasks.md) for the provider-specific parameters and requirements.

