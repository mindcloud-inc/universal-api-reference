# Webpushr: Get Subscriber Count



```
POST https://connect.mindcloud.co/v2/universal/apps/webpushr/actions/get-subscriber-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webpushr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webpushr/actions/get-subscriber-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webpushr/actions/get-subscriber-count/run', {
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
      "activeSubscribers": "string",
      "totalLifeTimeSubscribers": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeSubscribers` | string | Active subscribers for the site. |
| `totalLifeTimeSubscribers` | string | Total lifetime subscribers for the site. |

## Native endpoint

Through the native Webpushr API, this operation is `GET /site/subscriber_count` (base URL `https://api.webpushr.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-subscriber-count.md) for the provider-specific parameters and requirements.

