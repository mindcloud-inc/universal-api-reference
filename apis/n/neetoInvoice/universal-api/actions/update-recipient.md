# NeetoInvoice: Update Recipient

Updates an existing recipient in NeetoInvoice.

```
POST https://connect.mindcloud.co/v2/universal/apps/neetoInvoice/actions/update-recipient/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NeetoInvoice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/neetoInvoice/actions/update-recipient/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/neetoInvoice/actions/update-recipient/run', {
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
| `clientId` | string | no | Parent client identifier. |
| `recipientId` | string | no | Recipient identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "recipient": {
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": "string",
        "lastName": "Chen",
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
| `recipient.email` | string |  |
| `recipient.firstName` | string |  |
| `recipient.id` | string |  |
| `recipient.lastName` | string |  |
| `recipient.updatedAt` | string |  |

## Native endpoint

Through the native NeetoInvoice API, this operation is `PUT /clients/{client_id}/recipients/{recipient_id}` (base URL `https://{{credentials.workspaceSubdomain}}.neetoinvoice.com/api/external/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-recipient.md) for the provider-specific parameters and requirements.

