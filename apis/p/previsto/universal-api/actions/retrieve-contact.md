# Previsto: Retrieve Contact

Retrieves a contact from Previsto.

```
POST https://connect.mindcloud.co/v2/universal/apps/previsto/actions/retrieve-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Previsto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/previsto/actions/retrieve-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/previsto/actions/retrieve-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Previsto contact ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accessKey": "string",
      "accountingMode": {},
      "accountingTime": {},
      "address": {},
      "appartment": {},
      "archived": true,
      "city": {},
      "countryCode": "string",
      "createdBy": "string",
      "createdDate": "string",
      "customer": true,
      "ean": {},
      "email": "ava@example.com",
      "id": "string",
      "invoiceDelivery": {},
      "lastModifiedBy": "string",
      "lastModifiedDate": "string",
      "location": [
        1
      ],
      "name": "Ava Chen",
      "note": {},
      "notificationDeliveryMethods": {},
      "notificationEvents": {},
      "notifyBeforeWork": true,
      "number": {},
      "onHold": true,
      "payingContactId": {},
      "phone": {},
      "planningGroupBinderId": {},
      "postalCode": {},
      "registrationNo": {},
      "remoteId": {},
      "remoteOrderId": {},
      "serviceWindow": {
        "endTime": "string",
        "startTime": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessKey` | string |  |
| `accountingMode` | object |  |
| `accountingTime` | object |  |
| `address` | object |  |
| `appartment` | object |  |
| `archived` | boolean |  |
| `city` | object |  |
| `countryCode` | string |  |
| `createdBy` | string |  |
| `createdDate` | string |  |
| `customer` | boolean |  |
| `ean` | object |  |
| `email` | string |  |
| `id` | string |  |
| `invoiceDelivery` | object |  |
| `lastModifiedBy` | string |  |
| `lastModifiedDate` | string |  |
| `location[]` | number |  |
| `name` | string |  |
| `note` | object |  |
| `notificationDeliveryMethods` | object |  |
| `notificationEvents` | object |  |
| `notifyBeforeWork` | boolean |  |
| `number` | object |  |
| `onHold` | boolean |  |
| `payingContactId` | object |  |
| `phone` | object |  |
| `planningGroupBinderId` | object |  |
| `postalCode` | object |  |
| `registrationNo` | object |  |
| `remoteId` | object |  |
| `remoteOrderId` | object |  |
| `serviceWindow.endTime` | string |  |
| `serviceWindow.startTime` | string |  |

## Native endpoint

Through the native Previsto API, this operation is `GET /contacts/:id` (base URL `https://api.previsto.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-contact.md) for the provider-specific parameters and requirements.

