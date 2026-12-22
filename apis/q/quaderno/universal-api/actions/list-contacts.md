# Quaderno: List Contacts

Retrieves contact records from Quaderno.

```
POST https://connect.mindcloud.co/v2/universal/apps/quaderno/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quaderno `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quaderno/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quaderno/actions/list-contacts/run', {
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
| `processorId` | string | no | Filter contacts by processor ID. |
| `q` | string | no | Filter contacts by full name, email, or tax ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "city": "string",
      "country": "string",
      "createdAt": 1,
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": 1,
      "kind": "string",
      "language": "string",
      "lastName": {},
      "notes": {},
      "permalink": "https://example.com",
      "phone1": {},
      "postalCode": "string",
      "processor": {},
      "processorId": {},
      "region": "string",
      "streetLine1": "string",
      "streetLine2": {},
      "taxId": {},
      "taxStatus": "string",
      "web": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string |  |
| `country` | string |  |
| `createdAt` | number |  |
| `email` | string |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `id` | number |  |
| `kind` | string |  |
| `language` | string |  |
| `lastName` | object |  |
| `notes` | object |  |
| `permalink` | string |  |
| `phone1` | object |  |
| `postalCode` | string |  |
| `processor` | object |  |
| `processorId` | object |  |
| `region` | string |  |
| `streetLine1` | string |  |
| `streetLine2` | object |  |
| `taxId` | object |  |
| `taxStatus` | string |  |
| `web` | object |  |

## Native endpoint

Through the native Quaderno API, this operation is `GET /contacts` (base URL `https://sandbox-quadernoapp.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

