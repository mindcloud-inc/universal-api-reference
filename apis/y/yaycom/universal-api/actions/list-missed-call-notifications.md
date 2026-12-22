# Yay.com: List Missed Call Notifications

Retrieves missed call notifications from Yay.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-missed-call-notifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yay.com `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-missed-call-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yaycom/actions/list-missed-call-notifications/run', {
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
      "emailAddress": "ava@example.com",
      "includeVoicemailAnswered": true,
      "uuid": "string",
      "voipNumberUuid": "string",
      "voipUserUuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emailAddress` | string |  |
| `includeVoicemailAnswered` | boolean |  |
| `uuid` | string |  |
| `voipNumberUuid` | string |  |
| `voipUserUuid` | string |  |

## Native endpoint

Through the native Yay.com API, this operation is `GET /voip/missed-call` (base URL `https://api.yay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-missed-call-notifications.md) for the provider-specific parameters and requirements.

