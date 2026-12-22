# ScrapFly: List Crawled URLs

Retrieves crawled URLs from ScrapFly.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/list-crawled-ur-ls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapFly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/list-crawled-ur-ls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "crawlerUuid": "bf7282d8-818f-4a17-b3d7-a97a8f49ee65"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapFly/actions/list-crawled-ur-ls/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "crawlerUuid": "bf7282d8-818f-4a17-b3d7-a97a8f49ee65"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `crawlerUuid` | string | yes | Crawler job identifier returned when a crawl starts. Example: `bf7282d8-818f-4a17-b3d7-a97a8f49ee65`. |
| `status` | string | no | Optional crawl URL status filter, such as visited or failed. Example: `visited`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ScrapFly API returns.

## Native endpoint

Through the native ScrapFly API, this operation is `GET /crawl/:crawlerUuid/urls` (base URL `https://api.scrapfly.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-crawled-ur-ls.md) for the provider-specific parameters and requirements.

