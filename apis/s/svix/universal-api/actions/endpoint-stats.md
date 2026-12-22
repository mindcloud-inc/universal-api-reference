# Svix: Endpoint Stats

Retrieves statistics for a specific Svix endpoint.

```
POST https://connect.mindcloud.co/v2/universal/apps/svix/actions/endpoint-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Svix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/svix/actions/endpoint-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/svix/actions/endpoint-stats/run', {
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
      "fail": 1,
      "pending": 1,
      "sending": 1,
      "success": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fail` | number |  |
| `pending` | number |  |
| `sending` | number |  |
| `success` | number |  |

## Native endpoint

Through the native Svix API, this operation is `GET /api/v1/app/{app_id}/endpoint/{endpoint_id}/stats` (base URL `https://api.us.svix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/endpoint-stats.md) for the provider-specific parameters and requirements.

