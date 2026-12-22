# SMSGlobal: List Dedicated Numbers

Retrieves dedicated numbers from the SMSGlobal account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-dedicated-numbers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGlobal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-dedicated-numbers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-dedicated-numbers/run', {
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
      "dedicatedNumbers": [
        {
          "autoReplyMessage": "string",
          "autoReplyOrigin": "string",
          "emailAddress": "ava@example.com",
          "httpCallbackUrl": "https://example.com",
          "id": 1,
          "isAutoReplyEnabled": true,
          "msisdn": "string",
          "type": "string",
          "userId": 1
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
| `dedicatedNumbers[].autoReplyMessage` | string | Automatic reply message. |
| `dedicatedNumbers[].autoReplyOrigin` | string | Origin used for the automatic reply. |
| `dedicatedNumbers[].emailAddress` | string | Email destination for incoming SMS. |
| `dedicatedNumbers[].httpCallbackUrl` | string | HTTP callback URL for incoming SMS. |
| `dedicatedNumbers[].id` | number | Dedicated number identifier. |
| `dedicatedNumbers[].isAutoReplyEnabled` | boolean | Whether auto reply messages are enabled. |
| `dedicatedNumbers[].msisdn` | string | Dedicated mobile number. |
| `dedicatedNumbers[].type` | string | Incoming message handling mode. |
| `dedicatedNumbers[].userId` | number | Owner account identifier. |

## Native endpoint

Through the native SMSGlobal API, this operation is `GET /v2/dedicated-number` (base URL `https://api.smsglobal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dedicated-numbers.md) for the provider-specific parameters and requirements.

