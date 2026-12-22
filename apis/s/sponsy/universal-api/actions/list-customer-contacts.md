# Sponsy: List Customer Contacts

Retrieves customer contacts from Sponsy.

```
POST https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/list-customer-contacts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sponsy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/list-customer-contacts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/list-customer-contacts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | Customer ID from Sponsy. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactable": true,
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "primary": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactable` | boolean |  |
| `email` | string |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `primary` | boolean |  |

## Native endpoint

Through the native Sponsy API, this operation is `GET /v1/customers/:customerId/contacts` (base URL `https://api.getsponsy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-contacts.md) for the provider-specific parameters and requirements.

