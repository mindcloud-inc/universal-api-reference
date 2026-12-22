# Instasent: Get Stream Contact



```
POST https://connect.mindcloud.co/v2/universal/apps/instasent/actions/get-stream-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instasent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instasent/actions/get-stream-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string",
    "datasource": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instasent/actions/get-stream-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "string",
      "datasource": "string",
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Instasent project uid. Use the uid value from List Projects, not the internal project id. |
| `datasource` | string | yes | Datasource identifier. |
| `userId` | string | yes | Audience user identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contact": {
        "audienceId": "string",
        "contactData": {
          "_country_code": "string",
          "_email": "ava@example.com",
          "_first_name": "Ava",
          "_last_name": "Chen",
          "_phone_mobile": "string",
          "_user_id": "string"
        },
        "contactId": "string",
        "createdAt": "string",
        "customTag": {},
        "datasourceSequence": 1,
        "deleted": true,
        "hasErrors": {},
        "id": "string",
        "temporaryContactId": {},
        "updatedAt": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contact.audienceId` | string |  |
| `contact.contactData._country_code` | string |  |
| `contact.contactData._email` | string |  |
| `contact.contactData._first_name` | string |  |
| `contact.contactData._last_name` | string |  |
| `contact.contactData._phone_mobile` | string |  |
| `contact.contactData._user_id` | string |  |
| `contact.contactId` | string |  |
| `contact.createdAt` | string |  |
| `contact.customTag` | object |  |
| `contact.datasourceSequence` | number |  |
| `contact.deleted` | boolean |  |
| `contact.hasErrors` | object |  |
| `contact.id` | string |  |
| `contact.temporaryContactId` | object |  |
| `contact.updatedAt` | string |  |

## Native endpoint

Through the native Instasent API, this operation is `GET /project/:project/datasource/:datasource/stream/contacts/:userId` (base URL `https://api.instasent.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stream-contact.md) for the provider-specific parameters and requirements.

