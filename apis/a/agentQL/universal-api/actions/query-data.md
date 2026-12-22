# AgentQL: Query Data

Queries structured data from web pages with AgentQL.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentQL/actions/query-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AgentQL `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentQL/actions/query-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentQL/actions/query-data/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | no |  |
| `prompt` | string | no |  |
| `url` | string | no |  |
| `html` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params` | object | no |  |
| `params.waitFor` | number | no |  |
| `params.isScrollToBottomEnabled` | boolean | no |  |
| `params.mode` | string | no |  |
| `params.isScreenshotEnabled` | boolean | no |  |
| `params.browserProfile` | string | no |  |
| `params.proxy` | object | no |  |
| `params.proxy.type` | string | no |  |
| `params.proxy.countryCode` | string | no |  |
| `params.proxy.url` | string | no |  |
| `params.proxy.username` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AgentQL API returns.

## Native endpoint

Through the native AgentQL API, this operation is `POST /v1/query-data` (base URL `https://api.agentql.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-data.md) for the provider-specific parameters and requirements.

