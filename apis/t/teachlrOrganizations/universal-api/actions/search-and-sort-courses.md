# Teachlr Organizations: Search And Sort Courses



```
POST https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/search-and-sort-courses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teachlr Organizations `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/search-and-sort-courses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "search": "plan",
    "sort": "title"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/search-and-sort-courses/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "search": "plan",
      "sort": "title"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | yes | Word or phrase to search in course title, subtitle, or description. Default: `plan`. |
| `sort` | string | yes | Course field to sort by. Default: `title`. |
| `ord` | string | no | Sort direction. Default: `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expired": true,
      "headline": "string",
      "id": 1,
      "language": "string",
      "numSales": 1,
      "price": "string",
      "slug": "string",
      "status": "string",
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
| `expired` | boolean |  |
| `headline` | string |  |
| `id` | number |  |
| `language` | string |  |
| `numSales` | number |  |
| `price` | string |  |
| `slug` | string |  |
| `status` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Teachlr Organizations API, this operation is `GET /courses/available` (base URL `https://api.teachlr.com/mindcloudteachlr337933/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-and-sort-courses.md) for the provider-specific parameters and requirements.

