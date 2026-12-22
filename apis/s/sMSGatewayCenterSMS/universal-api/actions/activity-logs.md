# SMSGatewayCenter SMS: Activity Logs



```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGatewayCenterSMS/actions/activity-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGatewayCenter SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGatewayCenterSMS/actions/activity-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGatewayCenterSMS/actions/activity-logs/run', {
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
      "response": {
        "action": "string",
        "api": "string",
        "code": 1,
        "count": 1,
        "data": {
          "logs": [
            [
              {}
            ]
          ],
          "pagination": {}
        },
        "msg": "string",
        "status": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response.action` | string | Provider action name. |
| `response.api` | string | Provider API family. |
| `response.code` | number | Provider response code. |
| `response.count` | number | Returned log count. |
| `response.data.logs[]` | array<object> | Activity-log rows. |
| `response.data.pagination` | object | Provider pagination metadata. |
| `response.msg` | string | Provider message. |
| `response.status` | string | Provider status label. |

## Native endpoint

Through the native SMSGatewayCenter SMS API, this operation is `GET /SMSApi/activity/read` (base URL `https://unify.smsgateway.center`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/activity-logs.md) for the provider-specific parameters and requirements.

