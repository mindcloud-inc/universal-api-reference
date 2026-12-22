# Split CSV: Retrieve Profile

Retrieves the current user profile from Split CSV.

```
POST https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/retrieve-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Split CSV `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/retrieve-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/splitCSV/actions/retrieve-profile/run', {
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
      "defaultRetention": 1,
      "email": "ava@example.com",
      "name": "Ava Chen",
      "perFileNotifications": true,
      "provider": "string",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultRetention` | number | The default retention period in days. |
| `email` | string | The account email address. |
| `name` | string | The account display name. |
| `perFileNotifications` | boolean | Whether per-file webhook notifications are enabled. |
| `provider` | string | The account authentication provider. |
| `timezone` | string | The account timezone. |

## Native endpoint

Through the native Split CSV API, this operation is `GET /app/v1/account/profile` (base URL `https://www.splitcsv.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-profile.md) for the provider-specific parameters and requirements.

