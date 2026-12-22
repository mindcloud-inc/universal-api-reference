# Foreplay: Get Usage

Retrieves your Foreplay account usage details.

```
POST https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/get-usage/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Foreplay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/get-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/foreplay/actions/get-usage/run', {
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
      "end_date": "2026-05-07T12:00:00.000Z",
      "remaining_credits": 1,
      "start_date": "2026-05-07T12:00:00.000Z",
      "total_credits": 1,
      "user": {
        "email": "ava@example.com",
        "id": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end_date` | date |  |
| `remaining_credits` | number |  |
| `start_date` | date |  |
| `total_credits` | number |  |
| `user.email` | string |  |
| `user.id` | string |  |

## Native endpoint

Through the native Foreplay API, this operation is `GET /api/usage` (base URL `https://public.api.foreplay.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-usage.md) for the provider-specific parameters and requirements.

