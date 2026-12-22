# ChartMogul: List Subscription Events

Retrieves subscription events from ChartMogul.

```
POST https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-subscription-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChartMogul `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-subscription-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chartMogul/actions/list-subscription-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "amountInCents": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "dataSourceCustomerExternalId": "string",
      "dataSourceUuid": "string",
      "effectiveDate": "2026-05-07T12:00:00.000Z",
      "eventDate": "2026-05-07T12:00:00.000Z",
      "eventOrder": 1,
      "eventType": "string",
      "externalId": "string",
      "id": 1,
      "planExternalId": "string",
      "quantity": 1,
      "retractedEventId": 1,
      "subscriptionExternalId": "string",
      "subscriptionSetExternalId": "string",
      "taxAmountInCents": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountInCents` | number |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `dataSourceCustomerExternalId` | string |  |
| `dataSourceUuid` | string |  |
| `effectiveDate` | date |  |
| `eventDate` | date |  |
| `eventOrder` | number |  |
| `eventType` | string |  |
| `externalId` | string |  |
| `id` | number |  |
| `planExternalId` | string |  |
| `quantity` | number |  |
| `retractedEventId` | number |  |
| `subscriptionExternalId` | string |  |
| `subscriptionSetExternalId` | string |  |
| `taxAmountInCents` | number |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native ChartMogul API, this operation is `GET /subscription_events` (base URL `https://api.chartmogul.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-subscription-events.md) for the provider-specific parameters and requirements.

