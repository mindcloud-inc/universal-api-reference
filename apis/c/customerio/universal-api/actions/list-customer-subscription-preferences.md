# Customer.io: List Customer Subscription Preferences

Retrieves subscription preferences for a customer in Customer.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-customer-subscription-preferences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Customer.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-customer-subscription-preferences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "customer_id_123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-customer-subscription-preferences/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "customer_id_123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes | The ID of the customer to inspect. Example: `customer_id_123`. |
| `idType` | list<string> | no | The type of identifier provided in Customer ID. One of: `cio_id`, `email`, `id`. Example: `id`. |
| `language` | string | no | The language tag to use for translated subscription-center content. Example: `en`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "header": {},
      "id": "string",
      "identifiers": {},
      "topics": [
        {}
      ],
      "unsubscribed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `header` | object | The subscription preference header content. |
| `id` | string | The customer identifier. |
| `identifiers` | object | The customer identifier map returned by Customer.io. |
| `topics` | array<object> | Topic-level subscription preferences for the customer. |
| `unsubscribed` | boolean | Whether the customer is globally unsubscribed. |

## Native endpoint

Through the native Customer.io API, this operation is `GET /v1/customers/:customer_id/subscription_preferences` (base URL `https://api.customer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customer-subscription-preferences.md) for the provider-specific parameters and requirements.

