# Ahrefs: List Organic Competitors



```
POST https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-organic-competitors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ahrefs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-organic-competitors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "target": "string",
    "date": "2026-05-07T12:00:00.000Z",
    "country": "string",
    "select": "competitor_domain,domain_rating,keywords_common,traffic,value"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/list-organic-competitors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "target": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "country": "string",
      "select": "competitor_domain,domain_rating,keywords_common,traffic,value"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `target` | string | yes | Domain or URL to analyze. |
| `date` | date | yes | Report date in YYYY-MM-DD format. |
| `country` | string | yes | Two-letter ISO 3166-1 alpha-2 country code. |
| `select` | string | yes | Comma-separated competitor columns to return. Default: `competitor_domain,domain_rating,keywords_common,traffic,value`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ahrefs API returns.

## Native endpoint

Through the native Ahrefs API, this operation is `GET /site-explorer/organic-competitors` (base URL `https://api.ahrefs.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organic-competitors.md) for the provider-specific parameters and requirements.

