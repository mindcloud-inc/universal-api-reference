# Codeberg: List Notifications



```
POST https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-notifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Codeberg `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-notifications/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeberg/actions/list-notifications/run', {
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
      "id": 1,
      "pinned": true,
      "subject": {
        "html_url": "https://example.com",
        "state": "string",
        "title": "string",
        "type": "string",
        "url": "https://example.com"
      },
      "unread": true,
      "updated_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `pinned` | boolean |  |
| `subject.html_url` | string |  |
| `subject.state` | string |  |
| `subject.title` | string |  |
| `subject.type` | string |  |
| `subject.url` | string |  |
| `unread` | boolean |  |
| `updated_at` | date |  |
| `url` | string |  |

## Native endpoint

Through the native Codeberg API, this operation is `GET /notifications` (base URL `https://codeberg.org/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-notifications.md) for the provider-specific parameters and requirements.

