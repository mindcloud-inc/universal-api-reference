# Pinch Payments: Get Event

Retrieves an event from Pinch Payments.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinch Payments `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/get-event/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinchPayments/actions/get-event/run', {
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
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "eventId": "string",
        "payer": {
          "id": "string"
        }
      },
      "eventDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "merchantId": "string",
      "metadata": {
        "merchantName": "Ava Chen",
        "merchantStatus": "string",
        "payerName": "Ava Chen",
        "status": "string",
        "submissionDateUtc": "2026-05-07T12:00:00.000Z"
      },
      "type": "string",
      "webhooks": [
        {
          "id": "string",
          "requestEndUtc": "2026-05-07T12:00:00.000Z",
          "requestStartUtc": "2026-05-07T12:00:00.000Z",
          "responseCode": 1,
          "webhookId": "string",
          "webhookUri": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.eventId` | string |  |
| `data.payer.id` | string |  |
| `eventDate` | date |  |
| `id` | string |  |
| `merchantId` | string |  |
| `metadata.merchantName` | string |  |
| `metadata.merchantStatus` | string |  |
| `metadata.payerName` | string |  |
| `metadata.status` | string |  |
| `metadata.submissionDateUtc` | date |  |
| `type` | string |  |
| `webhooks[].id` | string |  |
| `webhooks[].requestEndUtc` | date |  |
| `webhooks[].requestStartUtc` | date |  |
| `webhooks[].responseCode` | number |  |
| `webhooks[].webhookId` | string |  |
| `webhooks[].webhookUri` | string |  |

## Native endpoint

Through the native Pinch Payments API, this operation is `GET /events/[:id]` (base URL `https://api.getpinch.com.au/live`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

