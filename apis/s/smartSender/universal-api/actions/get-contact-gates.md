# Smart Sender: Get Contact Gates

Retrieves a contact's available communication channels from Smart Sender.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-contact-gates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smart Sender `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-contact-gates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSender/actions/get-contact-gates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": "string"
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
| `contactId` | string | yes | The Smart Sender contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": {},
      "contact": {},
      "id": 1,
      "subscribed": true,
      "unreadMessages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | object |  |
| `contact` | object |  |
| `id` | number |  |
| `subscribed` | boolean |  |
| `unreadMessages` | number |  |

## Native endpoint

Through the native Smart Sender API, this operation is `GET /v1/contacts/:contactId/gates` (base URL `https://api.smartsender.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-contact-gates.md) for the provider-specific parameters and requirements.

