# Ahrefs: Get Keywords Overview



```
POST https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-keywords-overview/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ahrefs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-keywords-overview/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "country": "string",
    "keywords": "string",
    "select": "keyword,volume,difficulty,cpc,traffic_potential"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/get-keywords-overview/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "country": "string",
      "keywords": "string",
      "select": "keyword,volume,difficulty,cpc,traffic_potential"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `country` | string | yes | Two-letter ISO 3166-1 alpha-2 country code. |
| `keywords` | string | yes | Comma-separated keywords to show metrics for. |
| `select` | string | yes | Comma-separated keyword metric columns to return. Default: `keyword,volume,difficulty,cpc,traffic_potential`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ahrefs API returns.

## Native endpoint

Through the native Ahrefs API, this operation is `GET /keywords-explorer/overview` (base URL `https://api.ahrefs.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-keywords-overview.md) for the provider-specific parameters and requirements.

