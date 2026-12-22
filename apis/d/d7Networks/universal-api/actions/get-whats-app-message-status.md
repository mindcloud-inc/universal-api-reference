# D7 Networks: Get WhatsApp Message Status

Retrieves WhatsApp message status from D7 Networks.

```
POST https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-whats-app-message-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D7 Networks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-whats-app-message-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-whats-app-message-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Request ID returned by a WhatsApp send action. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "recipients": [
        {}
      ],
      "request_id": "string",
      "request_stage": "string",
      "schedule_time": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `recipients` | array<object> |  |
| `request_id` | string |  |
| `request_stage` | string |  |
| `schedule_time` | date |  |

## Native endpoint

Through the native D7 Networks API, this operation is `GET /whatsapp/v2/report/:requestId` (base URL `https://api.d7networks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-whats-app-message-status.md) for the provider-specific parameters and requirements.

