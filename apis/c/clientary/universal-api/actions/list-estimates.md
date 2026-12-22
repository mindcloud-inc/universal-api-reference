# Clientary: List Estimates

Retrieves estimates from your Clientary account.

```
POST https://connect.mindcloud.co/v2/universal/apps/clientary/actions/list-estimates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clientary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clientary/actions/list-estimates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clientary/actions/list-estimates/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "allowReincrement": true,
      "attachmentCurrentPage": 1,
      "attachments": [
        {}
      ],
      "attachmentsEnabled": true,
      "attachmentsRelations": [
        {}
      ],
      "attachmentTotalCount": 1,
      "attachmentTotalPages": 1,
      "clientId": 1,
      "clientViewUrl": "https://example.com",
      "comments": [
        {}
      ],
      "compoundTax": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currencyCode": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "deliveryDate": "2026-05-07T12:00:00.000Z",
      "estimateItems": [
        {}
      ],
      "expirationDate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "note": "string",
      "number": "string",
      "po": "string",
      "recipients": [
        {}
      ],
      "scope": "string",
      "secret": "string",
      "shippingAddress": "string",
      "shippingCity": "string",
      "shippingCountry": "string",
      "shippingEnabled": true,
      "shippingName": "Ava Chen",
      "shippingPhone": "string",
      "shippingState": "string",
      "shippingZip": "string",
      "showTotals": true,
      "showUnits": true,
      "sortTimestamp": "2026-05-07T12:00:00.000Z",
      "status": 1,
      "subtotal": 1,
      "tax": 1,
      "tax2": 1,
      "tax2Enabled": true,
      "tax2Label": "string",
      "tax3": 1,
      "tax3Label": "string",
      "taxLabel": "string",
      "title": "string",
      "totalCost": 1,
      "totalTax": 1,
      "totalTax2": 1,
      "totalTax3": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowReincrement` | boolean |  |
| `attachmentCurrentPage` | number |  |
| `attachments` | array<object> |  |
| `attachmentsEnabled` | boolean |  |
| `attachmentsRelations` | array<object> |  |
| `attachmentTotalCount` | number |  |
| `attachmentTotalPages` | number |  |
| `clientId` | number |  |
| `clientViewUrl` | string |  |
| `comments` | array<object> |  |
| `compoundTax` | boolean |  |
| `createdAt` | date |  |
| `currencyCode` | string |  |
| `date` | date |  |
| `deliveryDate` | date |  |
| `estimateItems` | array<object> |  |
| `expirationDate` | date |  |
| `id` | number |  |
| `note` | string |  |
| `number` | string |  |
| `po` | string |  |
| `recipients` | array<object> |  |
| `scope` | string |  |
| `secret` | string |  |
| `shippingAddress` | string |  |
| `shippingCity` | string |  |
| `shippingCountry` | string |  |
| `shippingEnabled` | boolean |  |
| `shippingName` | string |  |
| `shippingPhone` | string |  |
| `shippingState` | string |  |
| `shippingZip` | string |  |
| `showTotals` | boolean |  |
| `showUnits` | boolean |  |
| `sortTimestamp` | date |  |
| `status` | number |  |
| `subtotal` | number |  |
| `tax` | number |  |
| `tax2` | number |  |
| `tax2Enabled` | boolean |  |
| `tax2Label` | string |  |
| `tax3` | number |  |
| `tax3Label` | string |  |
| `taxLabel` | string |  |
| `title` | string |  |
| `totalCost` | number |  |
| `totalTax` | number |  |
| `totalTax2` | number |  |
| `totalTax3` | number |  |
| `updatedAt` | date |  |
| `userId` | number |  |

## Native endpoint

Through the native Clientary API, this operation is `GET /estimates` (base URL `https://{{credentials.subdomain}}.clientary.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-estimates.md) for the provider-specific parameters and requirements.

