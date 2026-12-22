# Crexendo: List User Meetings

Retrieves meetings for a user in Crexendo.

```
POST https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/list-user-meetings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crexendo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/list-user-meetings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string",
    "user": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crexendo/actions/list-user-meetings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string",
      "user": "string"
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
| `domain` | string | yes | Domain identifier, for example apps.mindcloud.co. |
| `user` | string | yes | User extension or identifier, for example 1000. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chat-session-id": "string",
      "core-server": "string",
      "current_timestamp": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "domain": "string",
      "id": 1,
      "user": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chat-session-id` | string |  |
| `core-server` | string |  |
| `current_timestamp` | date |  |
| `description` | string |  |
| `domain` | string |  |
| `id` | number |  |
| `user` | string |  |

## Native endpoint

Through the native Crexendo API, this operation is `GET /domains/:domain/users/:user/meetings` (base URL `https://ns-api.com/ns-api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-meetings.md) for the provider-specific parameters and requirements.

