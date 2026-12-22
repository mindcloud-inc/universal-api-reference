# PayWhirl: Get Customer Profile

Retrieves a customer's profile from PayWhirl.

```
POST https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/get-customer-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PayWhirl `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/get-customer-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payWhirl/actions/get-customer-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | number | yes | The PayWhirl customer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addresses": [
        {
          "city": "string",
          "country": "string",
          "firstName": "Ava",
          "id": 1,
          "lastName": "Chen",
          "state": "string"
        }
      ],
      "answers": [
        {
          "answer": "string",
          "label": "string"
        }
      ],
      "customer": {
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": 1,
        "lastName": "Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addresses[].city` | string |  |
| `addresses[].country` | string |  |
| `addresses[].firstName` | string |  |
| `addresses[].id` | number |  |
| `addresses[].lastName` | string |  |
| `addresses[].state` | string |  |
| `answers[].answer` | string |  |
| `answers[].label` | string |  |
| `customer.email` | string |  |
| `customer.firstName` | string |  |
| `customer.id` | number |  |
| `customer.lastName` | string |  |

## Native endpoint

Through the native PayWhirl API, this operation is `GET /customer/profile/{id}` (base URL `https://api.paywhirl.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer-profile.md) for the provider-specific parameters and requirements.

