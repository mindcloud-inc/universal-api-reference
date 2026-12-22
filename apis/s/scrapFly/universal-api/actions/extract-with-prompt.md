# ScrapFly: Extract With Prompt

Retrieves extracted data from ScrapFly using an LLM prompt.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/extract-with-prompt/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapFly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/extract-with-prompt/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "body": "<html><body><h1>Example</h1></body></html>",
    "contentType": "text/html",
    "extractionPrompt": "Extract the page title and return JSON."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/extract-with-prompt/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "body": "<html><body><h1>Example</h1></body></html>",
      "contentType": "text/html",
      "extractionPrompt": "Extract the page title and return JSON."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | string | yes | Raw document content to extract from. Example: `<html><body><h1>Example</h1></body></html>`. |
| `contentType` | string | yes | Content type of the raw body, such as text/html or application/json. Example: `text/html`. |
| `extractionPrompt` | string | yes | LLM instruction describing what to extract from the provided document. Example: `Extract the page title and return JSON.`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ScrapFly API returns.

## Native endpoint

Through the native ScrapFly API, this operation is `POST /extraction` (base URL `https://api.scrapfly.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-with-prompt.md) for the provider-specific parameters and requirements.

