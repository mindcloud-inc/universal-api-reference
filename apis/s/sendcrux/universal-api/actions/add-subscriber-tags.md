# Sendcrux: Add Subscriber Tags

Updates a subscriber in Sendcrux by adding tags.

```
POST https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/add-subscriber-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sendcrux `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/add-subscriber-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tag": "string",
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendcrux/actions/add-subscriber-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tag": "string",
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tag` | string | yes | A comma-separated list of tags to add to the subscriber. |
| `uid` | string | yes | The unique identifier of the subscriber to tag. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": 1,
      "subscriber_uid": "string",
      "tags": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `status` | number |  |
| `subscriber_uid` | string |  |
| `tags` | array<string> |  |

## Native endpoint

Through the native Sendcrux API, this operation is `POST /api/v1/subscribers/:uid/add-tag` (base URL `https://sendcrux.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-subscriber-tags.md) for the provider-specific parameters and requirements.

