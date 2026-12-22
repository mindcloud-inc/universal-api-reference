# Stream: Search Channels

Finds channels in Stream by filter criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/stream/actions/search-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stream/actions/search-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stream/actions/search-channels/run', {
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
| `filterConditions` | object | no | Channel query filter object. |
| `limit` | number | no | Maximum number of channels to return. |
| `offset` | number | no | Result offset for pagination. |
| `sort[]` | array<object> | no | Sort descriptors array. |
| `state` | boolean | no | Whether to include channel state. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channels": [
        {}
      ],
      "duration": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channels` | array<object> |  |
| `duration` | string |  |

## Native endpoint

Through the native Stream API, this operation is `POST /channels` (base URL `https://chat.stream-io-api.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-channels.md) for the provider-specific parameters and requirements.

