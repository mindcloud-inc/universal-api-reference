# Quizell: Update Customer

Updates an existing customer in Quizell.

```
POST https://connect.mindcloud.co/v2/universal/apps/quizell/actions/update-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quizell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quizell/actions/update-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerData": {},
    "leadId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quizell/actions/update-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerData": {},
      "leadId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerData` | object | yes | Customer data payload. |
| `leadId` | number | yes | The ID of the customer to update. |
| `customerCustomData` | object | no | Optional custom customer fields payload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address1": "string",
      "address2": "string",
      "city": "string",
      "country": "string",
      "custom_fields_data": [
        {}
      ],
      "date": "string",
      "email": "ava@example.com",
      "full_name": "Ava Chen",
      "lead_id": 1,
      "organisation": "string",
      "phone_number": "string",
      "quiz_id": 1,
      "result_history": "string",
      "state": "string",
      "terms_conditions": true,
      "website": "string",
      "zip_code": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address1` | string |  |
| `address2` | string |  |
| `city` | string |  |
| `country` | string |  |
| `custom_fields_data` | array<object> |  |
| `date` | string |  |
| `email` | string |  |
| `full_name` | string |  |
| `lead_id` | number |  |
| `organisation` | string |  |
| `phone_number` | string |  |
| `quiz_id` | number |  |
| `result_history` | string |  |
| `state` | string |  |
| `terms_conditions` | boolean |  |
| `website` | string |  |
| `zip_code` | string |  |

## Native endpoint

Through the native Quizell API, this operation is `PUT /customers/update/:lead_id` (base URL `https://api.quizell.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-customer.md) for the provider-specific parameters and requirements.

