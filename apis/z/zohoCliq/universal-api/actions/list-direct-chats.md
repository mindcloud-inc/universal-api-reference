# Zoho Cliq: List Direct Chats

Retrieves direct chats from Zoho Cliq.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-direct-chats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Cliq `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-direct-chats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/list-direct-chats/run', {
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
| `limit` | number | no | The number of chats to retrieve. Maximum 100. |
| `modifiedBefore` | string | no | Only include chats whose last message was sent before this time. |
| `modifiedAfter` | string | no | Only include chats whose last message was sent after this time. |
| `drafts` | boolean | no | When true, only chats containing drafts are returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chats": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chats` | array<object> |  |

## Native endpoint

Through the native Zoho Cliq API, this operation is `GET /chats` (base URL `https://cliq.zoho.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-direct-chats.md) for the provider-specific parameters and requirements.

