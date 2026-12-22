# Scrape Creators: Get LinkedIn Company Page

Retrieves a LinkedIn company page from Scrape Creators.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linked-in-company-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape Creators `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linked-in-company-page/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeCreators/actions/get-linked-in-company-page/run', {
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
| `url` | string | yes | LinkedIn company URL |

## Response

```json
{
  "success": true,
  "data": [
    {
      "coverImage": "string",
      "credits_remaining": 1,
      "description": "string",
      "employeeCount": 1,
      "employees": [
        {}
      ],
      "followers": 1,
      "founded": 1,
      "funding": {},
      "handle": "string",
      "headquarters": "string",
      "id": 1,
      "industry": "string",
      "location": {},
      "logo": "string",
      "name": "Ava Chen",
      "paginationToken": "string",
      "posts": [
        {}
      ],
      "similarPages": [
        {}
      ],
      "size": "string",
      "slogan": "string",
      "specialties": [
        "string"
      ],
      "success": true,
      "type": "string",
      "url": "https://example.com",
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `coverImage` | string |  |
| `credits_remaining` | number |  |
| `description` | string |  |
| `employeeCount` | number |  |
| `employees` | array<object> |  |
| `followers` | number |  |
| `founded` | number |  |
| `funding` | object |  |
| `handle` | string |  |
| `headquarters` | string |  |
| `id` | number |  |
| `industry` | string |  |
| `location` | object |  |
| `logo` | string |  |
| `name` | string |  |
| `paginationToken` | string |  |
| `posts` | array<object> |  |
| `similarPages` | array<object> |  |
| `size` | string |  |
| `slogan` | string |  |
| `specialties` | array<string> |  |
| `success` | boolean |  |
| `type` | string |  |
| `url` | string |  |
| `website` | string |  |

## Native endpoint

Through the native Scrape Creators API, this operation is `GET /v1/linkedin/company` (base URL `https://api.scrapecreators.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-linked-in-company-page.md) for the provider-specific parameters and requirements.

