# noCRM.io: List Lead Comments

Retrieves lead comments from noCRM.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-lead-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a noCRM.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-lead-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/noCRMio/actions/list-lead-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `leadId` | string | yes | Lead ID. |
| `direction` | string | no | Sort direction for returned comments. Default: `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commentedItem": {
        "id": 1,
        "item": "string"
      },
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "isPinned": true,
      "rawContent": "string",
      "user": {
        "email": "ava@example.com",
        "firstname": "Ava",
        "id": 1,
        "lastname": "Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commentedItem.id` | number |  |
| `commentedItem.item` | string |  |
| `content` | string |  |
| `createdAt` | date |  |
| `id` | number |  |
| `isPinned` | boolean |  |
| `rawContent` | string |  |
| `user.email` | string |  |
| `user.firstname` | string |  |
| `user.id` | number |  |
| `user.lastname` | string |  |

## Native endpoint

Through the native noCRM.io API, this operation is `GET /leads/:lead_id/comments` (base URL `{{credentials.baseUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lead-comments.md) for the provider-specific parameters and requirements.

