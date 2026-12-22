# Retently: Get Customer

Retrieves a customer from Retently by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/retently/actions/get-customer/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Retently `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retently/actions/get-customer/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retently/actions/get-customer/run', {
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
| `customerId` | string | yes | Customer Id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyId": "string",
      "companyName": "Ava Chen",
      "createdDate": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "integrationsLists": [
        "string"
      ],
      "isAnonymous": true,
      "isAtRisk": true,
      "isEmailDeliverable": true,
      "isInQueue": true,
      "isInQueueSetAt": "string",
      "jobTitle": "string",
      "lastName": "Chen",
      "lastSurveySent": {},
      "location": {},
      "phoneNumber": "string",
      "properties": [
        {}
      ],
      "source": "string",
      "surveySubscriptionStatus": {},
      "syncId": "string",
      "tags": [
        "string"
      ],
      "updatedDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyId` | string |  |
| `companyName` | string |  |
| `createdDate` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `integrationsLists` | array<string> |  |
| `isAnonymous` | boolean |  |
| `isAtRisk` | boolean |  |
| `isEmailDeliverable` | boolean |  |
| `isInQueue` | boolean |  |
| `isInQueueSetAt` | string |  |
| `jobTitle` | string |  |
| `lastName` | string |  |
| `lastSurveySent` | object |  |
| `location` | object |  |
| `phoneNumber` | string |  |
| `properties` | array<object> |  |
| `source` | string |  |
| `surveySubscriptionStatus` | object |  |
| `syncId` | string |  |
| `tags` | array<string> |  |
| `updatedDate` | string |  |

## Native endpoint

Through the native Retently API, this operation is `GET /api/v2/customers/:customerId` (base URL `https://app.retently.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-customer.md) for the provider-specific parameters and requirements.

