# ECI Bolt: List Customers



```
POST https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-customers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ECI Bolt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-customers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCIBolt/actions/list-customers/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `refreshToken` | string | no | Token used to get the changed customers, returned on the last page of the customers. You should only send the refresh_token or the next_batch. |
| `refresh` | string | no | Return only directly changed records when value is "self" |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingAddress": {
        "address1": "string",
        "address2": "string",
        "city": "string",
        "state": "string",
        "zip": "string"
      },
      "billingContact": {
        "cellphone": "string",
        "email": "ava@example.com",
        "fax": "string",
        "fullname": "Ava Chen",
        "phone": "string"
      },
      "corporateAddress": {
        "address1": "string",
        "address2": "string",
        "city": "string",
        "state": "string",
        "zip": "string"
      },
      "corporateContact": {
        "cellphone": "string",
        "email": "ava@example.com",
        "fax": "string",
        "fullname": "Ava Chen",
        "phone": "string"
      },
      "email": "ava@example.com",
      "emailConfirmationToSupervisor": true,
      "externalId": "string",
      "id": 1,
      "name": "Ava Chen",
      "notes": "string",
      "optOutAutoConfirmation": true,
      "optOutEmailConfirmation": true,
      "phone": "string",
      "poRequired": true,
      "status": "string",
      "supervisor": "string",
      "workOrderNotes": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingAddress` | object |  |
| `billingAddress.address1` | string |  |
| `billingAddress.address2` | string |  |
| `billingAddress.city` | string |  |
| `billingAddress.state` | string |  |
| `billingAddress.zip` | string |  |
| `billingContact` | object |  |
| `billingContact.cellphone` | string |  |
| `billingContact.email` | string |  |
| `billingContact.fax` | string |  |
| `billingContact.fullname` | string |  |
| `billingContact.phone` | string |  |
| `corporateAddress` | object |  |
| `corporateAddress.address1` | string |  |
| `corporateAddress.address2` | string |  |
| `corporateAddress.city` | string |  |
| `corporateAddress.state` | string |  |
| `corporateAddress.zip` | string |  |
| `corporateContact` | object |  |
| `corporateContact.cellphone` | string |  |
| `corporateContact.email` | string |  |
| `corporateContact.fax` | string |  |
| `corporateContact.fullname` | string |  |
| `corporateContact.phone` | string |  |
| `email` | string |  |
| `emailConfirmationToSupervisor` | boolean |  |
| `externalId` | string |  |
| `id` | number |  |
| `name` | string |  |
| `notes` | string |  |
| `optOutAutoConfirmation` | boolean |  |
| `optOutEmailConfirmation` | boolean |  |
| `phone` | string |  |
| `poRequired` | boolean |  |
| `status` | string |  |
| `supervisor` | string |  |
| `workOrderNotes` | string |  |

## Native endpoint

Through the native ECI Bolt API, this operation is `GET /open/v1/customers` (base URL `https://app.bolttech.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-customers.md) for the provider-specific parameters and requirements.

