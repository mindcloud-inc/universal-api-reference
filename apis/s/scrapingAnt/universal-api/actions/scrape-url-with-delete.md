# ScrapingAnt: Scrape URL With DELETE

Scrapes a URL with a forwarded DELETE request in ScrapingAnt.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingAnt/actions/scrape-url-with-delete/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingAnt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingAnt/actions/scrape-url-with-delete/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/api/item/123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingAnt/actions/scrape-url-with-delete/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/api/item/123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Fully qualified URL to scrape with a forwarded DELETE request. Example: `https://example.com/api/item/123`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `body` | string | no | Body data to forward with the DELETE request when the target URL expects a request body. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "html": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `html` | string | Scraped page HTML returned after forwarding the DELETE request. |

## Native endpoint

Through the native ScrapingAnt API, this operation is `DELETE /general` (base URL `https://api.scrapingant.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scrape-url-with-delete.md) for the provider-specific parameters and requirements.

