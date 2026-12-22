# Zoominfo: Enrich News

Enriches company news with ZoomInfo data.

```
POST https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-news/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoominfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-news/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zoominfo/actions/enrich-news/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | number | no | The id of the company you are searching for |
| `limit` | number | no | Number of articles to return per page, the maximum limit is 100. |
| `page` | number | no | Provides the results for the given page, used in conjunction with limit. |
| `categories[]` | array<string> | no | Category of news articles. Accepts an Array of String. See the 'News Categories' endpoint for values. |
| `url[]` | array<string> | no | Search news by URL strings. Accepts an Array of String. Minimum of 5 characters per input |
| `pageDateMin` | string | no | Specify the earliest publishing date for news articles returned. For example, 2020-01-01 will return all news articles published on or after Jan 1, 2020. |
| `pageDateMax` | string | no | Specify the latest publishing date for news articles articles. For example, 2020-01-31 will return all new articles published on or before Jan 31, 2020. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categories": [
        "string"
      ],
      "company": [
        {}
      ],
      "description": "string",
      "domain": "string",
      "imageUrl": "https://example.com",
      "pageDate": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categories` | array<string> |  |
| `company` | array<object> |  |
| `description` | string |  |
| `domain` | string |  |
| `imageUrl` | string |  |
| `pageDate` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Zoominfo API, this operation is `POST enrich/news` (base URL `https://api.zoominfo.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-news.md) for the provider-specific parameters and requirements.

