# Stream: Upsert Users

Creates or updates users in Stream.

```
POST https://connect.mindcloud.co/v2/universal/apps/stream/actions/upsert-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stream/actions/upsert-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "users": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stream/actions/upsert-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "users": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `users` | object | yes | Map of user IDs to user objects to upsert. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "duration": "string",
      "membershipDeletionTaskId": "string",
      "users": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `duration` | string |  |
| `membershipDeletionTaskId` | string |  |
| `users` | object |  |

## Native endpoint

Through the native Stream API, this operation is `POST /users` (base URL `https://chat.stream-io-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-users.md) for the provider-specific parameters and requirements.

