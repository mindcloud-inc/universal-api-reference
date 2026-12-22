# ChatBotKit: Fetch Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/fetch-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChatBotKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/fetch-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatBotKit/actions/fetch-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | string | yes | The ID of the contact to retrieve |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "description": "string",
      "email": "ava@example.com",
      "fingerprint": "string",
      "id": "string",
      "name": "Ava Chen",
      "nick": "string",
      "phone": "string",
      "preferences": "string",
      "updatedAt": 1,
      "verifiedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `description` | string |  |
| `email` | string |  |
| `fingerprint` | string |  |
| `id` | string |  |
| `name` | string |  |
| `nick` | string |  |
| `phone` | string |  |
| `preferences` | string |  |
| `updatedAt` | number |  |
| `verifiedAt` | number |  |

## Native endpoint

Through the native ChatBotKit API, this operation is `GET /contact/{contactId}/fetch` (base URL `https://api.chatbotkit.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-contact.md) for the provider-specific parameters and requirements.

