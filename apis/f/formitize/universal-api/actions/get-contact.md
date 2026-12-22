# Formitize: Get Contact

Retrieves a contact from Formitize.

```
POST https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Formitize `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formitize/actions/get-contact/run', {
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
| `clientId` | string | no | Formitize client ID. |
| `contactId` | string | no | Formitize contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "custom": [
        {}
      ],
      "email": "ava@example.com",
      "firstName": "Ava",
      "homePhone": "string",
      "homePhoneAreaCode": "string",
      "id": "string",
      "lastName": "Chen",
      "mobile": "string",
      "mobileAreaCode": "string",
      "workPhone": "string",
      "workPhoneAreaCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `custom` | array<object> |  |
| `email` | string |  |
| `firstName` | string |  |
| `homePhone` | string |  |
| `homePhoneAreaCode` | string |  |
| `id` | string |  |
| `lastName` | string |  |
| `mobile` | string |  |
| `mobileAreaCode` | string |  |
| `workPhone` | string |  |
| `workPhoneAreaCode` | string |  |

## Native endpoint

Through the native Formitize API, this operation is `GET /crm/client/:clientID/contact/:contactID` (base URL `https://service.formitize.com/api/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

