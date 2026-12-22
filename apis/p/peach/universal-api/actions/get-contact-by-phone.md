# Peach: Get Contact By Phone

Retrieves a contact from Peach by phone number.

```
POST https://connect.mindcloud.co/v2/universal/apps/peach/actions/get-contact-by-phone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Peach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peach/actions/get-contact-by-phone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phoneNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peach/actions/get-contact-by-phone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phoneNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phoneNumber` | string | yes | The phone number to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contacts": [
        {
          "address": "string",
          "aptNumber": "string",
          "city": "string",
          "contactId": "string",
          "customProperties": {},
          "email": "ava@example.com",
          "firstName": "Ava",
          "groups": [
            "string"
          ],
          "lastName": "Chen",
          "street": "string",
          "streetNumber": "string",
          "telephone": "string",
          "zipCode": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contacts` | array<object> |  |
| `contacts[].address` | string |  |
| `contacts[].aptNumber` | string |  |
| `contacts[].city` | string |  |
| `contacts[].contactId` | string |  |
| `contacts[].customProperties` | object |  |
| `contacts[].email` | string |  |
| `contacts[].firstName` | string |  |
| `contacts[].groups` | array<string> |  |
| `contacts[].lastName` | string |  |
| `contacts[].street` | string |  |
| `contacts[].streetNumber` | string |  |
| `contacts[].telephone` | string |  |
| `contacts[].zipCode` | string |  |

## Native endpoint

Through the native Peach API, this operation is `POST /getContact` (base URL `https://api.peach-in.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-contact-by-phone.md) for the provider-specific parameters and requirements.

