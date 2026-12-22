# Customer.io: List Customers, Attributes, and Devices

Retrieves customers, attributes, and devices from Customer.io by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-customers-attributes-and-devices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Customer.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-customers-attributes-and-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": "mc_local_play_20260306"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customerio/actions/list-customers-attributes-and-devices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": "mc_local_play_20260306"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<string> | yes | An array of 1 to 100 customer IDs. Example: `mc_local_play_20260306`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {},
      "devices": [
        {}
      ],
      "id": "string",
      "identifiers": {},
      "timestamps": {},
      "unsubscribed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | object | The customer attributes object. |
| `devices` | array<object> | Devices associated with the customer. |
| `id` | string | The customer identifier. |
| `identifiers` | object | The customer identifier map returned by Customer.io. |
| `timestamps` | object | Attribute update timestamps keyed by field. |
| `unsubscribed` | boolean | Whether the customer is globally unsubscribed. |

## Native endpoint

Through the native Customer.io API, this operation is `POST /v1/customers/attributes` (base URL `https://api.customer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customers-attributes-and-devices.md) for the provider-specific parameters and requirements.

