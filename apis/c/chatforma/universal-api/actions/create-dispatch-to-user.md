# Chatforma: Create Dispatch To User

Creates a user dispatch in Chatforma.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/create-dispatch-to-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatforma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/create-dispatch-to-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": 1,
    "botUserId": 1,
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatforma/actions/create-dispatch-to-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": 1,
      "botUserId": 1,
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | number | yes |  |
| `botUserId` | number | yes |  |
| `content` | string | yes |  |
| `runAt` | string | no | Start date; if omitted, Chatforma dispatches immediately. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "data": [
        {
          "content": "string",
          "type": "string"
        }
      ],
      "delivered": 1,
      "destination": {
        "listId": 1,
        "userId": 1
      },
      "error": "string",
      "id": 1,
      "name": "Ava Chen",
      "runAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "type": "string",
      "undelivered": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botId` | number |  |
| `createdAt` | date |  |
| `data[].content` | string |  |
| `data[].type` | string |  |
| `delivered` | number |  |
| `destination.listId` | number |  |
| `destination.userId` | number |  |
| `error` | string |  |
| `id` | number |  |
| `name` | string |  |
| `runAt` | date |  |
| `status` | string |  |
| `type` | string |  |
| `undelivered` | number |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Chatforma API, this operation is `POST /bots/:botId/dispatch/user/:botUserId` (base URL `https://api.pro.chatforma.com/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-dispatch-to-user.md) for the provider-specific parameters and requirements.

