# Podio: Get User Status

Retrieves user status details from Podio.

```
POST https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-user-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Podio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-user-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/podio/actions/get-user-status/run', {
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
      "betas": [
        "string"
      ],
      "calendarCode": "string",
      "flags": [
        "string"
      ],
      "inbox": {},
      "inboxNew": 1,
      "mailbox": {},
      "messageUnreadCount": 1,
      "presence": {},
      "profile": {},
      "properties": {},
      "push": {},
      "referral": {},
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `betas` | array<string> |  |
| `calendarCode` | string |  |
| `flags` | array<string> |  |
| `inbox` | object |  |
| `inboxNew` | number |  |
| `mailbox` | object |  |
| `messageUnreadCount` | number |  |
| `presence` | object |  |
| `profile` | object |  |
| `properties` | object |  |
| `push` | object |  |
| `referral` | object |  |
| `user` | object |  |

## Native endpoint

Through the native Podio API, this operation is `GET /user/status` (base URL `https://api.podio.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-status.md) for the provider-specific parameters and requirements.

