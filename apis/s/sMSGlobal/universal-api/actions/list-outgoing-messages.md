# SMSGlobal: List Outgoing Messages

Retrieves outgoing messages from the SMSGlobal account.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-outgoing-messages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSGlobal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-outgoing-messages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSGlobal/actions/list-outgoing-messages/run', {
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
      "limit": 1,
      "messages": [
        {
          "dateTime": "2026-05-07T12:00:00.000Z",
          "destination": "string",
          "id": 1,
          "message": "string",
          "origin": "string",
          "outgoing_id": 1,
          "status": "string"
        }
      ],
      "offset": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `limit` | number | Number of outgoing message objects returned. |
| `messages[].dateTime` | date | The date the message was created in UTC. |
| `messages[].destination` | string | Destination mobile number. |
| `messages[].id` | number | Message part identifier. |
| `messages[].message` | string | Outgoing message content. |
| `messages[].origin` | string | Where the SMS appears to come from. |
| `messages[].outgoing_id` | number | Outgoing message identifier. |
| `messages[].status` | string | Message delivery status. |
| `offset` | number | Pagination offset. |
| `total` | number | Total number of outgoing message objects. |

## Native endpoint

Through the native SMSGlobal API, this operation is `GET /v2/sms` (base URL `https://api.smsglobal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-outgoing-messages.md) for the provider-specific parameters and requirements.

