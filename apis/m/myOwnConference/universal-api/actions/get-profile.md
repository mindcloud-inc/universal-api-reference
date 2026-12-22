# MyOwnConference: Get profile

Retrieves the current MyOwnConference account profile.

```
POST https://connect.mindcloud.co/v2/universal/apps/myOwnConference/actions/get-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MyOwnConference `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/myOwnConference/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/myOwnConference/actions/get-profile/run', {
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
      "company": "string",
      "email": "ava@example.com",
      "gateway": "string",
      "language": "string",
      "name": "Ava Chen",
      "subscribe": "string",
      "timemove": "string",
      "timezone": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string | Company name or billing entity. |
| `email` | string | Account email address. |
| `gateway` | string | Configured payment gateway. |
| `language` | string | Default account language. |
| `name` | string | Profile display name. |
| `subscribe` | string | News subscription flag. |
| `timemove` | string | Daylight saving handling flag. |
| `timezone` | number | Timezone offset in minutes. |

## Native endpoint

Through the native MyOwnConference API, this operation is `POST /` (base URL `https://api.mywebinar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile.md) for the provider-specific parameters and requirements.

