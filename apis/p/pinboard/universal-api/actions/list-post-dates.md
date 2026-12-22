# Pinboard: List Post Dates



```
POST https://connect.mindcloud.co/v2/universal/apps/pinboard/actions/list-post-dates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinboard/actions/list-post-dates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinboard/actions/list-post-dates/run', {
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
| `tag` | string | no | Filter by up to three tags. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "date": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of bookmarks on that date. |
| `date` | date | Bookmark date bucket. |

## Native endpoint

Through the native Pinboard API, this operation is `GET /posts/dates` (base URL `https://api.pinboard.in/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-post-dates.md) for the provider-specific parameters and requirements.

