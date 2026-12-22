# Tender Support: Get Article

Retrieves a knowledge base article from Tender Support.

```
POST https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/get-article/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tender Support `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/get-article/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "faqId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tenderSupport/actions/get-article/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "faqId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `faqId` | number | yes | The Tender knowledge-base article ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "beta": true,
      "body": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "formattedBody": "string",
      "href": "string",
      "htmlHref": "string",
      "important": true,
      "keywords": "string",
      "permalink": "https://example.com",
      "publishedAt": "2026-05-07T12:00:00.000Z",
      "ratingNegative": 1,
      "ratingPositive": 1,
      "sectionHref": "string",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `beta` | boolean |  |
| `body` | string |  |
| `createdAt` | date |  |
| `formattedBody` | string |  |
| `href` | string |  |
| `htmlHref` | string |  |
| `important` | boolean |  |
| `keywords` | string |  |
| `permalink` | string |  |
| `publishedAt` | date |  |
| `ratingNegative` | number |  |
| `ratingPositive` | number |  |
| `sectionHref` | string |  |
| `title` | string |  |
| `updatedAt` | date |  |
| `version` | number |  |

## Native endpoint

Through the native Tender Support API, this operation is `GET /faqs/:faqId` (base URL `https://api.tenderapp.com/help`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-article.md) for the provider-specific parameters and requirements.

