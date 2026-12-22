# Ahrefs: Run Batch Analysis



```
POST https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/run-batch-analysis/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ahrefs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/run-batch-analysis/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "select[]": "domain_rating,backlinks,refdomains,org_traffic",
    "targets[]": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ahrefs/actions/run-batch-analysis/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "select[]": "domain_rating,backlinks,refdomains,org_traffic",
      "targets[]": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `select[]` | array<string> | yes | Fields to include in the batch analysis response. Example: `domain_rating,backlinks,refdomains,org_traffic`. |
| `targets[]` | array<object> | yes | Targets to analyze. Each target includes a URL plus mode and protocol. Example: `[object Object]`. |
| `country` | string | no | Two-letter ISO 3166-1 alpha-2 country code. |
| `volumeMode` | string | no | Search volume calculation mode: monthly or average. Default: `monthly`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ahrefs API returns.

## Native endpoint

Through the native Ahrefs API, this operation is `POST /batch-analysis/batch-analysis` (base URL `https://api.ahrefs.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-batch-analysis.md) for the provider-specific parameters and requirements.

