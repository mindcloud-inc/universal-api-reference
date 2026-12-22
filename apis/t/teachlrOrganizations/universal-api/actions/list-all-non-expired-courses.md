# Teachlr Organizations: List All Non-Expired Courses



```
POST https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/list-all-non-expired-courses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teachlr Organizations `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/list-all-non-expired-courses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teachlrOrganizations/actions/list-all-non-expired-courses/run', {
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
| `search` | string | no | Word or phrase to match against course title, headline, or description. |
| `sort` | string | no | Course attribute to sort by, such as created_at or title. |
| `ord` | string | no | Sort direction: asc or desc. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cover": {},
      "created_at": "string",
      "description": "string",
      "expired": true,
      "headline": "string",
      "id": 1,
      "in_home": true,
      "is_public": true,
      "language": "string",
      "slug": "string",
      "status": "string",
      "title": "string",
      "url": "https://example.com",
      "views": 1,
      "visits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cover` | object |  |
| `created_at` | string |  |
| `description` | string |  |
| `expired` | boolean |  |
| `headline` | string |  |
| `id` | number |  |
| `in_home` | boolean |  |
| `is_public` | boolean |  |
| `language` | string |  |
| `slug` | string |  |
| `status` | string |  |
| `title` | string |  |
| `url` | string |  |
| `views` | number |  |
| `visits` | number |  |

## Native endpoint

Through the native Teachlr Organizations API, this operation is `GET /courses/all` (base URL `https://api.teachlr.com/mindcloudteachlr337933/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-non-expired-courses.md) for the provider-specific parameters and requirements.

