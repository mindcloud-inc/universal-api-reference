# Jotform: Get User Settings

Retrieves user settings from Jotform.

```
POST https://connect.mindcloud.co/v2/universal/apps/jotform/actions/get-user-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jotform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jotform/actions/get-user-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jotform/actions/get-user-settings/run', {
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
      "email": "ava@example.com",
      "language": "string",
      "status": "string",
      "time_zone": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `language` | string |  |
| `status` | string |  |
| `time_zone` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Jotform API, this operation is `GET /user/settings` (base URL `https://api.jotform.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-settings.md) for the provider-specific parameters and requirements.

