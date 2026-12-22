# Restream: List Event Recordings

Retrieves event recordings from Restream.

```
POST https://connect.mindcloud.co/v2/universal/apps/restream/actions/list-event-recordings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Restream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/restream/actions/list-event-recordings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/restream/actions/list-event-recordings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | The UUID of the event whose recordings to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audio": [
        {}
      ],
      "primaryVideos": [
        {}
      ],
      "secondaryVideos": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audio` | array<object> |  |
| `primaryVideos` | array<object> |  |
| `secondaryVideos` | array<object> |  |

## Native endpoint

Through the native Restream API, this operation is `GET /user/events/:eventId/recordings` (base URL `https://api.restream.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-event-recordings.md) for the provider-specific parameters and requirements.

