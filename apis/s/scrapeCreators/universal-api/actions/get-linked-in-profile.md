# Scrape Creators: Get LinkedIn Profile

Retrieves a LinkedIn profile from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linked-in-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linked-in-profile/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linked-in-profile/run', {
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
| `url` | string | yes | LinkedIn profile URL |

## Response

```json
{
  "success": true,
  "data": [
    {
      "about": "string",
      "articles": [
        {}
      ],
      "credits_remaining": 1,
      "education": [
        {}
      ],
      "experience": [
        {}
      ],
      "followers": 1,
      "image": "string",
      "location": "string",
      "name": "Ava Chen",
      "projects": [
        {}
      ],
      "publications": [
        {}
      ],
      "recommendations": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `about` | string |  |
| `articles` | array<object> |  |
| `credits_remaining` | number |  |
| `education` | array<object> |  |
| `experience` | array<object> |  |
| `followers` | number |  |
| `image` | string |  |
| `location` | string |  |
| `name` | string |  |
| `projects` | array<object> |  |
| `publications` | array<object> |  |
| `recommendations` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v1/linkedin/profile` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-linked-in-profile.md) for the provider-specific parameters and requirements.

