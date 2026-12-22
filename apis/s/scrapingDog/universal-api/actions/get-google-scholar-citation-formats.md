# ScrapingDog: Get Google Scholar Citation Formats

Retrieves Google Scholar citation formats through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-scholar-citation-formats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-scholar-citation-formats/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/get-google-scholar-citation-formats/run', {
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
| `query` | string | yes | Citation identifier or query token to retrieve Google Scholar citation formats. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "citations": {
        "snippet": "string",
        "title": "string"
      },
      "links": {
        "link": "https://example.com",
        "name": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `citations` | array<object> |  |
| `citations.snippet` | string |  |
| `citations.title` | string |  |
| `links` | array<object> |  |
| `links.link` | string |  |
| `links.name` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google_scholar/cite` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-google-scholar-citation-formats.md) for the provider-specific parameters and requirements.

