# Verifalia: Get Contact Method

Retrieves a contact method from Verifalia.

```
POST https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/get-contact-method/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verifalia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/get-contact-method/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string",
    "contactMethodId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/get-contact-method/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string",
      "contactMethodId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | The Verifalia user ID. |
| `contactMethodId` | string | yes | The Verifalia contact method ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activatedOn": "string",
      "createdOn": "string",
      "displayName": "Ava Chen",
      "emailAddress": "ava@example.com",
      "id": "string",
      "status": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activatedOn` | string | When the contact method was activated, if available. |
| `createdOn` | string | When the contact method was created. |
| `displayName` | string | The contact method display name. |
| `emailAddress` | string | The email address bound to the contact method. |
| `id` | string | The contact method ID. |
| `status` | string | The contact method status. |
| `type` | string | The contact method type. |

## Native endpoint

Through the native Verifalia API, this operation is `GET /users/{user-id}/contact-methods/{contact-method-id}` (base URL `https://api-1.verifalia.com/v2.7`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-method.md) for the provider-specific parameters and requirements.

