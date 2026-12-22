# Agent.ai: Get Web Page Content

Retrieves web page text from Agent.ai by URL or domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-web-page-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-web-page-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agentai/actions/get-web-page-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | URL of the web page to extract text from. |
| `mode` | string | no | Crawler mode: scrape for one page, crawl for up to 100 pages. Default: `scrape`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metadata": {},
      "response": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metadata` | object | Metadata extracted from the target web page. |
| `response` | string | Extracted text content from the requested web page or domain. |
| `status` | number | HTTP status code returned by Agent.ai for the action response. |

## Native endpoint

Through the native Agent.ai API, this operation is `POST /action/grab_web_text` (base URL `https://api-lr.agent.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-web-page-content.md) for the provider-specific parameters and requirements.

