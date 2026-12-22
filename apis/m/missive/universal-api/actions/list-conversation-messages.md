# Missive: List Conversation Messages

Retrieves messages from a Missive conversation.

```
POST https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Missive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/missive/actions/list-conversation-messages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Conversation ID. |
| `limit` | number | no | Number of messages returned. Default and max 10. |
| `until` | number | no | Unix timestamp used to paginate with the oldest message delivered_at value from the previous page. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": {},
      "createdAt": 1,
      "deliveredAt": 1,
      "externalId": {},
      "fromField": {
        "id": "string",
        "name": "Ava Chen",
        "username": "Ava Chen"
      },
      "id": "string",
      "preview": "string",
      "toFields": [
        {
          "id": "string",
          "name": "Ava Chen",
          "username": "Ava Chen"
        }
      ],
      "type": "string",
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | object |  |
| `createdAt` | number |  |
| `deliveredAt` | number |  |
| `externalId` | object |  |
| `fromField.id` | string |  |
| `fromField.name` | string |  |
| `fromField.username` | string |  |
| `id` | string |  |
| `preview` | string |  |
| `toFields[].id` | string |  |
| `toFields[].name` | string |  |
| `toFields[].username` | string |  |
| `type` | string |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native Missive API, this operation is `GET /conversations/:id/messages` (base URL `https://public.missiveapp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conversation-messages.md) for the provider-specific parameters and requirements.

