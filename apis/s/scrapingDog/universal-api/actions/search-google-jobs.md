# ScrapingDog: Search Google Jobs

Retrieves Google Jobs search results through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-jobs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-jobs/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-jobs/run', {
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
| `query` | string | yes | Search query for Google Jobs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobs_results": {
        "apply_links": {
          "link": "https://example.com",
          "title": "https://example.com"
        },
        "company_name": "Ava Chen",
        "description": "string",
        "extensions": [
          "string"
        ],
        "location": "string",
        "title": "string",
        "url": "https://example.com",
        "via": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobs_results` | array<object> |  |
| `jobs_results.apply_links` | array<object> |  |
| `jobs_results.apply_links.link` | string |  |
| `jobs_results.apply_links.title` | string |  |
| `jobs_results.company_name` | string |  |
| `jobs_results.description` | string |  |
| `jobs_results.extensions` | array<string> |  |
| `jobs_results.location` | string |  |
| `jobs_results.title` | string |  |
| `jobs_results.url` | string |  |
| `jobs_results.via` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google_jobs` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-jobs.md) for the provider-specific parameters and requirements.

