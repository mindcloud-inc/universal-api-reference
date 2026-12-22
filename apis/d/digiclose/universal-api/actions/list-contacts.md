# Digiclose: List Contacts



```
POST https://connect.mindcloud.co/v2/universal/apps/digiclose/actions/list-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Digiclose `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/digiclose/actions/list-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/digiclose/actions/list-contacts/run', {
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
| `exact` | string | no | Set to 1 for exact matches instead of partial matches. |
| `search` | string | no | Search contacts by name, email, phone, or company. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "email": "ava@example.com",
      "fields": [
        {
          "id": 1,
          "required": true,
          "value": "string"
        }
      ],
      "formatted": "string",
      "id": 1,
      "phone": {},
      "values": {
        "city": {},
        "company": "string",
        "country": {},
        "email": "ava@example.com",
        "firstname": {},
        "lastname": {},
        "phone": {},
        "postcode": {},
        "state": {},
        "street": {}
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string |  |
| `email` | string |  |
| `fields[].id` | number |  |
| `fields[].required` | boolean |  |
| `fields[].value` | string |  |
| `formatted` | string |  |
| `id` | number |  |
| `phone` | object |  |
| `values.city` | object |  |
| `values.company` | string |  |
| `values.country` | object |  |
| `values.email` | string |  |
| `values.firstname` | object |  |
| `values.lastname` | object |  |
| `values.phone` | object |  |
| `values.postcode` | object |  |
| `values.state` | object |  |
| `values.street` | object |  |

## Native endpoint

Through the native Digiclose API, this operation is `GET /contacts` (base URL `https://app.digiclose.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contacts.md) for the provider-specific parameters and requirements.

