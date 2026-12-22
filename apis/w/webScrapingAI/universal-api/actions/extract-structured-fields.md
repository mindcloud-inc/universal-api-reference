# WebScraping.AI: Extract Structured Fields



```
POST https://connect.mindcloud.co/v2/universal/apps/webScrapingAI/actions/extract-structured-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WebScraping.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webScrapingAI/actions/extract-structured-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com",
    "fields": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webScrapingAI/actions/extract-structured-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com",
      "fields": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL of the webpage to extract structured fields from. |
| `fields` | object | yes | Field-to-description object used to tell WebScraping.AI what structured values to extract. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native WebScraping.AI API returns.

## Native endpoint

Through the native WebScraping.AI API, this operation is `GET /ai/fields` (base URL `https://api.webscraping.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-structured-fields.md) for the provider-specific parameters and requirements.

