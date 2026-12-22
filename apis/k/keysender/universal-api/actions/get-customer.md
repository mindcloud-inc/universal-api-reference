# Keysender: Get Customer

Retrieves a customer from Keysender.

```
POST https://connect.mindcloud.co/v2/universal/apps/keysender/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Keysender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keysender/actions/get-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keysender/actions/get-customer/run', {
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
| `id` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": 1,
      "language": "string",
      "lastName": "Chen",
      "listType": "string",
      "marketingFlag": true,
      "notes": "string",
      "organizationId": 1,
      "phone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Customer email. |
| `firstName` | string | Customer first name. |
| `id` | number | Customer identifier. |
| `language` | string | Customer language code. |
| `lastName` | string | Customer last name. |
| `listType` | string | Customer list type. |
| `marketingFlag` | boolean | Marketing opt-in flag. |
| `notes` | string | Customer notes. |
| `organizationId` | number | Organization identifier. |
| `phone` | string | Customer phone number. |

## Native endpoint

Through the native Keysender API, this operation is `GET /customer` (base URL `https://panel.keysender.co.uk/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

