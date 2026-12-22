# CustomerX: Find Contact

Finds a contact in CustomerX by search filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/customerX/actions/find-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CustomerX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerX/actions/find-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customerX/actions/find-contact/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "birthday": "string",
      "client": {},
      "client_id": 1,
      "created_at": "string",
      "custom_attributes": [
        {}
      ],
      "email": "ava@example.com",
      "external_id_contact": "string",
      "id": 1,
      "is_principal": true,
      "name": "Ava Chen",
      "note": "string",
      "occupation": "string",
      "phones": [
        "string"
      ],
      "type_contact": {},
      "type_contact_id": 1,
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `birthday` | string |  |
| `client` | object |  |
| `client_id` | number |  |
| `created_at` | string |  |
| `custom_attributes` | array<object> |  |
| `email` | string |  |
| `external_id_contact` | string |  |
| `id` | number |  |
| `is_principal` | boolean |  |
| `name` | string |  |
| `note` | string |  |
| `occupation` | string |  |
| `phones` | array<string> |  |
| `type_contact` | object |  |
| `type_contact_id` | number |  |
| `updated_at` | string |  |

## Native endpoint

Through the native CustomerX API, this operation is `GET /api/v1/contacts/find` (base URL `https://sandbox.api.customerx.com.br`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-contact.md) for the provider-specific parameters and requirements.

