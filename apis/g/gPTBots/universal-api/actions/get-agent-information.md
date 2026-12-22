# GPTBots: Get Agent Information

Retrieves the configured agent information from GPTBots.

```
POST https://connect.mindcloud.co/v2/universal/apps/gPTBots/actions/get-agent-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GPTBots `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gPTBots/actions/get-agent-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gPTBots/actions/get-agent-information/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GPTBots API returns.

## Native endpoint

Through the native GPTBots API, this operation is `GET /v1/bot/detail` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-agent-information.md) for the provider-specific parameters and requirements.

