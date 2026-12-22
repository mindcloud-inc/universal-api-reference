# Pachca (Admin): List Chats

Retrieves chats from the Pachca Admin API.

```
POST https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/list-chats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pachca (Admin) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/list-chats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/list-chats/run', {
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
| `lastMessageAtAfter` | date | no | Filter chats whose last message was created on or after this timestamp. |
| `lastMessageAtBefore` | date | no | Filter chats whose last message was created on or before this timestamp. |
| `limit` | number | no |  |
| `order` | string | no | Sort direction. |
| `sort` | string | no | Sort field. |
| `cursor` | string | no |  |
| `personal` | boolean | no |  |
| `availability` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "channel": true,
          "createdAt": "string",
          "id": 1,
          "lastMessageAt": "string",
          "meetRoomUrl": "https://example.com",
          "memberIds": [
            1
          ],
          "name": "Ava Chen",
          "ownerId": 1,
          "personal": true,
          "public": true
        }
      ],
      "meta": {
        "paginate": {
          "nextPage": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].channel` | boolean |  |
| `data[].createdAt` | string |  |
| `data[].id` | number |  |
| `data[].lastMessageAt` | string |  |
| `data[].meetRoomUrl` | string |  |
| `data[].memberIds[]` | number |  |
| `data[].name` | string |  |
| `data[].ownerId` | number |  |
| `data[].personal` | boolean |  |
| `data[].public` | boolean |  |
| `meta.paginate.nextPage` | string |  |

## Native endpoint

Through the native Pachca (Admin) API, this operation is `GET /chats` (base URL `https://api.pachca.com/api/shared/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-chats.md) for the provider-specific parameters and requirements.

