# D7 Messaging: Get Viber Status

Retrieves Viber delivery status from D7 Messaging.

```
POST https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-viber-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D7 Messaging `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-viber-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/d7Messaging/actions/get-viber-status/run', {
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
| `requestId` | string | yes | Request ID returned by Send Viber Message. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": "string",
      "messages": [
        {
          "country": "string",
          "msg_id": "string",
          "number_of_viber_message": 1,
          "recipient": "string",
          "schedule_time": "string",
          "status": "string",
          "viber_cost": 1
        }
      ],
      "request_id": "string",
      "total_recipients": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channel` | string |  |
| `messages[].country` | string |  |
| `messages[].msg_id` | string |  |
| `messages[].number_of_viber_message` | number |  |
| `messages[].recipient` | string |  |
| `messages[].schedule_time` | string |  |
| `messages[].status` | string |  |
| `messages[].viber_cost` | number |  |
| `request_id` | string |  |
| `total_recipients` | number |  |

## Native endpoint

Through the native D7 Messaging API, this operation is `GET /report/v1/viber-log/:request_id` (base URL `https://api.d7networks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-viber-status.md) for the provider-specific parameters and requirements.

