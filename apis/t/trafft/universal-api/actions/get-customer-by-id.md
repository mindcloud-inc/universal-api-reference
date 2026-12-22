# Trafft: Get Customer by ID

Retrieves a customer from Trafft by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/trafft/actions/get-customer-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trafft `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trafft/actions/get-customer-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trafft/actions/get-customer-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The Trafft customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "birthday": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "gender": "string",
      "id": 1,
      "last_name": "Chen",
      "phone_country_code": "string",
      "phone_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `birthday` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `gender` | string |  |
| `id` | number |  |
| `last_name` | string |  |
| `phone_country_code` | string |  |
| `phone_number` | string |  |

## Native endpoint

Through the native Trafft API, this operation is `GET /customers/:id` (base URL `https://mindcloud.admin.trafft.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-by-id.md) for the provider-specific parameters and requirements.

