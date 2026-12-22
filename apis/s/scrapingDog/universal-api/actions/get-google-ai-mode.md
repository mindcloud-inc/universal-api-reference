# ScrapingDog: Get Google AI Mode

Retrieves Google AI Mode results through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-ai-mode/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-ai-mode/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-ai-mode/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query to run for Google AI Mode. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "references": {
        "index": 1,
        "link": "https://example.com",
        "snippet": "string",
        "source": "string",
        "title": "string"
      },
      "textBlocks": {
        "snippet": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `references` | array<object> |  |
| `references.index` | number |  |
| `references.link` | string |  |
| `references.snippet` | string |  |
| `references.source` | string |  |
| `references.title` | string |  |
| `textBlocks` | array<object> |  |
| `textBlocks.snippet` | string |  |
| `textBlocks.type` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google/ai_mode` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-google-ai-mode.md) for the provider-specific parameters and requirements.

