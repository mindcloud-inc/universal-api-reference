# JetAPI: Get Delivery Status

Retrieves delivery status from JetAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/get-delivery-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a JetAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/get-delivery-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jetAPI/actions/get-delivery-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The JetAPI delivery identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "callbackUrl": "https://example.com",
      "externalId": "string",
      "id": 1,
      "operator": {},
      "phone": "string",
      "scheduledAt": "2026-05-07T12:00:00.000Z",
      "senderName": "Ava Chen",
      "simulateTyping": true,
      "status": {},
      "sum": "string",
      "totalSms": 1,
      "trafficCategory": 1,
      "utmMark": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `callbackUrl` | string |  |
| `externalId` | string |  |
| `id` | number |  |
| `operator` | object |  |
| `phone` | string |  |
| `scheduledAt` | date |  |
| `senderName` | string |  |
| `simulateTyping` | boolean |  |
| `status` | object |  |
| `sum` | string |  |
| `totalSms` | number |  |
| `trafficCategory` | number |  |
| `utmMark` | string |  |

## Native endpoint

Through the native JetAPI API, this operation is `GET /api/v1/delivery/:id` (base URL `https://api.jetapi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-delivery-status.md) for the provider-specific parameters and requirements.

