# Sonderplan: Get Calendar Subscriptions



```
POST https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-calendar-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sonderplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-calendar-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sonderplan/actions/get-calendar-subscriptions/run', {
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
      "bookingProperty": "string",
      "calendarUrl": "https://example.com",
      "enabled": true,
      "id": 1,
      "lastCheckedDate": 1,
      "lastCheckedFilesize": 1,
      "lastParsedDate": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookingProperty` | string |  |
| `calendarUrl` | string |  |
| `enabled` | boolean |  |
| `id` | number |  |
| `lastCheckedDate` | number |  |
| `lastCheckedFilesize` | number |  |
| `lastParsedDate` | number |  |

## Native endpoint

Through the native Sonderplan API, this operation is `GET /calendar-subscription/import` (base URL `https://api.sonderplan.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-calendar-subscriptions.md) for the provider-specific parameters and requirements.

