# 2Chat: Get Contact

Retrieves a contact from 2Chat.

```
POST https://connect.mindcloud.co/v2/universal/apps/chat/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 2Chat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chat/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactUuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chat/actions/get-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactUuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactUuid` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {
        "channelUuid": {},
        "details": [
          {
            "id": "string",
            "type": "string",
            "value": "string"
          }
        ],
        "firstName": "Ava",
        "lastName": "Chen",
        "lastUpdated": "2026-05-07T12:00:00.000Z",
        "name": "Ava Chen",
        "profilePicUrl": {},
        "uuid": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact.channelUuid` | object |  |
| `contact.details[].id` | string |  |
| `contact.details[].type` | string |  |
| `contact.details[].value` | string |  |
| `contact.firstName` | string |  |
| `contact.lastName` | string |  |
| `contact.lastUpdated` | date |  |
| `contact.name` | string |  |
| `contact.profilePicUrl` | object |  |
| `contact.uuid` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native 2Chat API, this operation is `GET /contacts/:contactUuid` (base URL `https://api.p.2chat.io/open`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

