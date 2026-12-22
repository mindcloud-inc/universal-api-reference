# Upstash Redis: Get Database Info

Retrieves database info from Upstash Redis.

```
POST https://connect.mindcloud.co/v2/universal/apps/upstashRedis/actions/get-database-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Upstash Redis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upstashRedis/actions/get-database-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upstashRedis/actions/get-database-info/run', {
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
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | string | Raw INFO output from the Redis database. |

## Native endpoint

Through the native Upstash Redis API, this operation is `GET /info` (base URL `https://choice-oriole-98954.upstash.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-database-info.md) for the provider-specific parameters and requirements.

