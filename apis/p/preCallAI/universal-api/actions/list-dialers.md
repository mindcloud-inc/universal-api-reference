# PreCallAI: List Dialers

Retrieves dialers from PreCallAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/preCallAI/actions/list-dialers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PreCallAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/preCallAI/actions/list-dialers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/preCallAI/actions/list-dialers/run', {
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
      "data": {
        "auth_token": "string",
        "dialer_type": "string",
        "id": "string",
        "name": "Ava Chen",
        "phone_number": "string",
        "sid": "string"
      },
      "message": "string",
      "status": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | List of dialers returned by PreCallAI. |
| `data.auth_token` | string | Provider auth token. |
| `data.dialer_type` | string | Dialer provider type. |
| `data.id` | string | Dialer ID. |
| `data.name` | string | Dialer name. |
| `data.phone_number` | string | Dialer phone number. |
| `data.sid` | string | Twilio or provider SID. |
| `message` | string | Provider status message for listing dialers. |
| `status` | number | HTTP-style status returned by PreCallAI. |
| `success` | boolean | Whether the dialer list request succeeded. |

## Native endpoint

Through the native PreCallAI API, this operation is `GET /dialer/list` (base URL `https://api.precallai.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dialers.md) for the provider-specific parameters and requirements.

