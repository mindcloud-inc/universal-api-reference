# ScrapFly: Download Crawl Artifact

Retrieves a crawl artifact from ScrapFly.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/download-crawl-artifact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapFly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/download-crawl-artifact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "crawlerUuid": "bf7282d8-818f-4a17-b3d7-a97a8f49ee65",
    "type": "warc"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/download-crawl-artifact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "crawlerUuid": "bf7282d8-818f-4a17-b3d7-a97a8f49ee65",
      "type": "warc"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `crawlerUuid` | string | yes | Crawler job identifier returned when a crawl starts. Example: `bf7282d8-818f-4a17-b3d7-a97a8f49ee65`. |
| `type` | string | yes | Artifact format to download, such as warc or har. Example: `warc`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ScrapFly API returns.

## Native endpoint

Through the native ScrapFly API, this operation is `GET /crawl/:crawlerUuid/artifact` (base URL `https://api.scrapfly.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-crawl-artifact.md) for the provider-specific parameters and requirements.

