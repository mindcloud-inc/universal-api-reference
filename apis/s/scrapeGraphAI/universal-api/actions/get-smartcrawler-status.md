# ScrapeGraphAI: Get SmartCrawler Status

Retrieves SmartCrawler task status from ScrapeGraphAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeGraphAI/actions/get-smartcrawler-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapeGraphAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeGraphAI/actions/get-smartcrawler-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "74dd6738-66b1-4480-90b8-cb30df8ae2fb"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeGraphAI/actions/get-smartcrawler-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "74dd6738-66b1-4480-90b8-cb30df8ae2fb"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | SmartCrawler task ID to retrieve. Example: `74dd6738-66b1-4480-90b8-cb30df8ae2fb`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "result": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `result` | object |  |
| `status` | string |  |

## Native endpoint

Through the native ScrapeGraphAI API, this operation is `GET /crawl/:task_id` (base URL `https://api.scrapegraphai.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-smartcrawler-status.md) for the provider-specific parameters and requirements.

