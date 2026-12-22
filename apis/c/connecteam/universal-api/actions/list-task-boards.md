# Connecteam: List Task Boards

Retrieve a list of task boards associated with the account

```
POST https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-task-boards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Connecteam `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-task-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connecteam/actions/list-task-boards/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "isArchived": true,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `isArchived` | boolean |  |
| `name` | string |  |

## Native endpoint

Through the native Connecteam API, this operation is `GET /tasks/v1/taskboards` (base URL `https://api.connecteam.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-boards.md) for the provider-specific parameters and requirements.

