# Smart Sender: Get Contact Info

Retrieves simplified contact details from Smart Sender.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-contact-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smart Sender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-contact-info/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-contact-info/run', {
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
| `contactId` | string | yes | The Smart Sender contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channels": [
        {}
      ],
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": 1,
      "identifier": "string",
      "lastName": "Chen",
      "notes": "string",
      "phone": "string",
      "tags": [
        {}
      ],
      "variables": [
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
| `channels` | array<object> |  |
| `email` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `id` | number |  |
| `identifier` | string |  |
| `lastName` | string |  |
| `notes` | string |  |
| `phone` | string |  |
| `tags` | array<object> |  |
| `variables` | array<object> |  |

## Native endpoint

Through the native Smart Sender API, this operation is `GET /v1/contacts/:contactId/info` (base URL `https://api.smartsender.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-info.md) for the provider-specific parameters and requirements.

