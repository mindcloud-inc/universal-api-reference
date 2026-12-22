# Kit: List Tags for Subscriber

Lists tags for a Kit subscriber.

```
POST https://connect.mindcloud.co/v2/universal/apps/kit/actions/list-tags-for-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kit/actions/list-tags-for-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriberId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kit/actions/list-tags-for-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriberId": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriberId` | number | yes | Kit subscriber ID whose tags should be listed. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeTotalCount` | boolean | no | Set to true to include total_count in the response. Kit notes this can make the request slower. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "end_cursor": "string",
        "has_next_page": true,
        "has_previous_page": true,
        "per_page": 1,
        "start_cursor": "string"
      },
      "tags": [
        {
          "id": 1,
          "name": "Ava Chen",
          "tagged_at": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object | Cursor pagination metadata. |
| `pagination.end_cursor` | string | Cursor for requesting the next page. |
| `pagination.has_next_page` | boolean | Whether a next page is available. |
| `pagination.has_previous_page` | boolean | Whether a previous page is available. |
| `pagination.per_page` | number | Returned page size. |
| `pagination.start_cursor` | string | Cursor for requesting the previous page. |
| `tags` | array<object> | Collection of tags assigned to the subscriber. |
| `tags[].id` | number | Tag ID. |
| `tags[].name` | string | Tag name. |
| `tags[].tagged_at` | date | Timestamp when the subscriber was tagged. |

## Native endpoint

Through the native Kit API, this operation is `GET /subscribers/:subscriber_id/tags` (base URL `https://api.kit.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-tags-for-subscriber.md) for the provider-specific parameters and requirements.

