# Quizell: List Customers

Finds customers in Quizell with search and pagination.

```
POST https://connect.mindcloud.co/v2/universal/apps/quizell/actions/list-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quizell `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quizell/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quizell/actions/list-customers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Search term to filter customers by name, email, etc. |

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

Through the native Quizell API, this operation is `GET /customers/list` (base URL `https://api.quizell.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-customers.md) for the provider-specific parameters and requirements.

