# Farmbrite: Create tool

Creates a new tool in Farmbrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/farmbrite/actions/create-tool/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Farmbrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/farmbrite/actions/create-tool/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/farmbrite/actions/create-tool/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `type` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "brand": "string",
      "contactId": "string",
      "costPerUnit": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customFields": "string",
      "datePurchased": "string",
      "description": "string",
      "electronicId": "string",
      "engine": "string",
      "estimatedValue": "string",
      "id": "string",
      "insured": true,
      "latitude": "string",
      "longitude": "string",
      "manualUrl": "https://example.com",
      "modelNumber": "string",
      "name": "Ava Chen",
      "plateNumber": "string",
      "purchased": true,
      "serialNumber": "string",
      "status": "string",
      "transmission": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "usageAlertEmail": "ava@example.com",
      "usageAlertInterval": "string",
      "usageAlertSent": "string",
      "usageLevel": "string",
      "usageUnit": "string",
      "year": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `brand` | string |  |
| `contactId` | string |  |
| `costPerUnit` | string |  |
| `createdAt` | date |  |
| `customFields` | string |  |
| `datePurchased` | string |  |
| `description` | string |  |
| `electronicId` | string |  |
| `engine` | string |  |
| `estimatedValue` | string |  |
| `id` | string |  |
| `insured` | boolean |  |
| `latitude` | string |  |
| `longitude` | string |  |
| `manualUrl` | string |  |
| `modelNumber` | string |  |
| `name` | string |  |
| `plateNumber` | string |  |
| `purchased` | boolean |  |
| `serialNumber` | string |  |
| `status` | string |  |
| `transmission` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `usageAlertEmail` | string |  |
| `usageAlertInterval` | string |  |
| `usageAlertSent` | string |  |
| `usageLevel` | string |  |
| `usageUnit` | string |  |
| `year` | string |  |

## Native endpoint

Through the native Farmbrite API, this operation is `POST /tools` (base URL `https://api.farmbrite.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-tool.md) for the provider-specific parameters and requirements.

