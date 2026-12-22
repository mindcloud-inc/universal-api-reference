# D7 Networks: Get SMS Message Status

Retrieves SMS delivery status from D7 Networks.

```
POST https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-sms-message-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a D7 Networks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-sms-message-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/d7Networks/actions/get-sms-message-status/run', {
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
| `requestId` | string | yes | Request ID returned by the Send SMS action. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channel": "string",
      "recipients": [
        {}
      ],
      "request_id": "string",
      "request_stage": "string",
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
| `recipients` | array<object> |  |
| `request_id` | string |  |
| `request_stage` | string |  |
| `total_recipients` | number |  |

## Native endpoint

Through the native D7 Networks API, this operation is `GET /report/v1/message-log/:requestId` (base URL `https://api.d7networks.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sms-message-status.md) for the provider-specific parameters and requirements.

