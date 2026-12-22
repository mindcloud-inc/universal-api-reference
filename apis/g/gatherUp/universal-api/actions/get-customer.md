# GatherUp: Get Customer

Retrieves detailed customer information from GatherUp.

```
POST https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GatherUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/get-customer/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gatherUp/actions/get-customer/run', {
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
| `customerId` | number | yes | Customer id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "businessId": 1,
      "createdAt": "string",
      "customId": "string",
      "email": "ava@example.com",
      "errorCode": 1,
      "errorMessage": "string",
      "firstName": "Ava",
      "jobId": "string",
      "lastName": "Chen",
      "phone": "string",
      "rating": "string",
      "statusInfo": "string",
      "unsubscribed": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `businessId` | number |  |
| `createdAt` | string |  |
| `customId` | string |  |
| `email` | string |  |
| `errorCode` | number |  |
| `errorMessage` | string |  |
| `firstName` | string |  |
| `jobId` | string |  |
| `lastName` | string |  |
| `phone` | string |  |
| `rating` | string |  |
| `statusInfo` | string |  |
| `unsubscribed` | string |  |

## Native endpoint

Through the native GatherUp API, this operation is `POST /customer/get` (base URL `https://app.gatherup.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

