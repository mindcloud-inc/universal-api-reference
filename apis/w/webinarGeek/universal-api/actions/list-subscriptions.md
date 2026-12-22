# WebinarGeek: List Subscriptions



```
POST https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebinarGeek `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/list-subscriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "confirmationLink": "https://example.com",
      "createdAt": 1,
      "eligibleToWatch": true,
      "email": "ava@example.com",
      "emailVerified": true,
      "firstname": "Ava",
      "id": 1,
      "unsubscribed": true,
      "watchLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confirmationLink` | string |  |
| `createdAt` | number |  |
| `eligibleToWatch` | boolean |  |
| `email` | string |  |
| `emailVerified` | boolean |  |
| `firstname` | string |  |
| `id` | number |  |
| `unsubscribed` | boolean |  |
| `watchLink` | string |  |

## Native endpoint

Through the native WebinarGeek API, this operation is `GET /subscriptions` (base URL `https://app.webinargeek.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-subscriptions.md) for the provider-specific parameters and requirements.

