# SendPulse: Get Account Information

Retrieves account profile information from SendPulse.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/get-account-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendPulse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendPulse/actions/get-account-information/run', {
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
      "avatar": "string",
      "city": "string",
      "country": "string",
      "currency": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": 1,
      "lang": "string",
      "last_name": "Chen",
      "locale": "string",
      "name": "Ava Chen",
      "phone": "string",
      "phone_confirm": true,
      "time_zone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string |  |
| `city` | string |  |
| `country` | string |  |
| `currency` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | number |  |
| `lang` | string |  |
| `last_name` | string |  |
| `locale` | string |  |
| `name` | string |  |
| `phone` | string |  |
| `phone_confirm` | boolean |  |
| `time_zone` | string |  |

## Native endpoint

Through the native SendPulse API, this operation is `GET /user/info` (base URL `https://api.sendpulse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-information.md) for the provider-specific parameters and requirements.

