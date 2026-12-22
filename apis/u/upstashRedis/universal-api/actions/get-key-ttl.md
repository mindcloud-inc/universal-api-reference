# Upstash Redis: Get Key TTL

Retrieves a key TTL from Upstash Redis.

```
POST https://connect.mindcloud.co/v2/universal/apps/upstashRedis/actions/get-key-ttl/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Upstash Redis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/upstashRedis/actions/get-key-ttl/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/upstashRedis/actions/get-key-ttl/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | Redis key whose TTL to inspect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | number | TTL in seconds, or Redis sentinel values such as -1 or -2. |

## Native endpoint

Through the native Upstash Redis API, this operation is `GET /ttl/:key` (base URL `https://choice-oriole-98954.upstash.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-key-ttl.md) for the provider-specific parameters and requirements.

