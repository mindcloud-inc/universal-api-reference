# Webcrawler API: Ping API

Retrieves API availability status from Webcrawler API.

```
POST https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/ping-api/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webcrawler API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/ping-api/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webcrawlerAPI/actions/ping-api/run', {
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider ping response message. |

## Native endpoint

Through the native Webcrawler API API, this operation is `GET /ping` (base URL `https://api.webcrawlerapi.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/ping-api.md) for the provider-specific parameters and requirements.

