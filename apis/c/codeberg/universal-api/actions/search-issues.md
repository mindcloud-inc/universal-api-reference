# Codeberg: Search Issues



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/search-issues/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/search-issues/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/search-issues/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "assets": [
        {
          "name": "Ava Chen"
        }
      ],
      "body": "string",
      "closed_at": "2026-05-07T12:00:00.000Z",
      "comments": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "due_date": "2026-05-07T12:00:00.000Z",
      "html_url": "https://example.com",
      "id": 1,
      "is_locked": true,
      "number": 1,
      "original_author": "string",
      "original_author_id": 1,
      "pin_order": 1,
      "ref": "string",
      "state": "string",
      "title": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "user": {
        "login": "string",
        "username": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assets[].name` | string |  |
| `body` | string |  |
| `closed_at` | date |  |
| `comments` | number |  |
| `created_at` | date |  |
| `due_date` | date |  |
| `html_url` | string |  |
| `id` | number |  |
| `is_locked` | boolean |  |
| `number` | number |  |
| `original_author` | string |  |
| `original_author_id` | number |  |
| `pin_order` | number |  |
| `ref` | string |  |
| `state` | string |  |
| `title` | string |  |
| `updated_at` | date |  |
| `url` | string |  |
| `user.login` | string |  |
| `user.username` | string |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /repos/issues/search` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-issues.md) for the provider-specific parameters and requirements.

