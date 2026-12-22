# ScrapingDog: Search Google Scholar Profiles

Retrieves Google Scholar profiles through ScrapingDog.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-scholar-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ScrapingDog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-scholar-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authorsQuery": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapingDog/actions/search-google-scholar-profiles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authorsQuery": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authorsQuery` | string | yes | Author name or query string to look up Google Scholar profiles. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "next": "string",
        "next_page_token": "string",
        "previous": "string",
        "previous_page_token": "string"
      },
      "profiles": {
        "affiliations": "string",
        "author_id": "string",
        "cited_by": 1,
        "email": "ava@example.com",
        "interests": {
          "link": "https://example.com",
          "scrapingdog_link": "https://example.com",
          "title": "string"
        },
        "link": "https://example.com",
        "scrapingdog_link": "https://example.com",
        "thumbnail": "string",
        "title": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.next_page_token` | string |  |
| `pagination.previous` | string |  |
| `pagination.previous_page_token` | string |  |
| `profiles` | array<object> |  |
| `profiles.affiliations` | string |  |
| `profiles.author_id` | string |  |
| `profiles.cited_by` | number |  |
| `profiles.email` | string |  |
| `profiles.interests` | array<object> |  |
| `profiles.interests.link` | string |  |
| `profiles.interests.scrapingdog_link` | string |  |
| `profiles.interests.title` | string |  |
| `profiles.link` | string |  |
| `profiles.scrapingdog_link` | string |  |
| `profiles.thumbnail` | string |  |
| `profiles.title` | string |  |

## Native endpoint

Through the native ScrapingDog API, this operation is `GET /google_scholar/profiles` (base URL `https://api.scrapingdog.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-scholar-profiles.md) for the provider-specific parameters and requirements.

