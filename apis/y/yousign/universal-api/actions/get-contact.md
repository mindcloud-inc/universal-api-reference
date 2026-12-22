# Yousign: Get Contact

Retrieves a contact from Yousign.

```
POST https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yousign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-contact/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yousign/actions/get-contact/run', {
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
| `contactId` | string | yes | The Yousign contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressCity": "string",
      "addressCountry": "string",
      "addressLine1": "string",
      "addressLine2": "string",
      "addressPostalCode": "string",
      "companyName": "Ava Chen",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "jobTitle": "string",
      "lastName": "Chen",
      "locale": "string",
      "phoneNumber": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addressCity` | string | Contact address city. |
| `addressCountry` | string | Contact address country. |
| `addressLine1` | string | Contact address line 1. |
| `addressLine2` | string | Contact address line 2. |
| `addressPostalCode` | string | Contact address postal code. |
| `companyName` | string | Contact company name. |
| `createdAt` | date | Contact creation timestamp. |
| `email` | string | Contact email address. |
| `firstName` | string | Contact first name. |
| `id` | string | Contact ID. |
| `jobTitle` | string | Contact job title. |
| `lastName` | string | Contact last name. |
| `locale` | string | Contact locale. |
| `phoneNumber` | string | Contact phone number in E.164 format. |
| `workspaceId` | string | Workspace ID associated with the contact. |

## Native endpoint

Through the native Yousign API, this operation is `GET /contacts/:contactId` (base URL `https://api-sandbox.yousign.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact.md) for the provider-specific parameters and requirements.

