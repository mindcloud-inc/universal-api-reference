# Chatling: Retrieve Contact

Retrieves a contact from Chatling.

```
POST https://connect.mindcloud.co/v2/universal/apps/chatling/actions/retrieve-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatling `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatling/actions/retrieve-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chatbotId": "string",
    "contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatling/actions/retrieve-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chatbotId": "string",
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
| `chatbotId` | string | yes | The chatbot ID. |
| `contactId` | string | yes | The contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "createdAt": "string",
      "email": "ava@example.com",
      "id": "string",
      "jobTitle": "string",
      "name": "Ava Chen",
      "phone": "string",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string | The company name of the contact. |
| `createdAt` | string | The date and time when the contact was created. |
| `email` | string | The email address of the contact. |
| `id` | string | The unique identifier of the contact. |
| `jobTitle` | string | The job title of the contact. |
| `name` | string | The name of the contact. |
| `phone` | string | The phone number of the contact. |
| `website` | string | The website URL of the contact. |

## Native endpoint

Through the native Chatling API, this operation is `GET /chatbots/:chatbotId/contacts/:contactId` (base URL `https://api.chatling.ai/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-contact.md) for the provider-specific parameters and requirements.

