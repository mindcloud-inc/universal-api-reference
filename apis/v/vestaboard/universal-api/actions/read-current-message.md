# Vestaboard: Read Current Message

Retrieves the current message from Vestaboard.

```
POST https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/read-current-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vestaboard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/read-current-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vestaboard/actions/read-current-message/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "currentMessage": {
        "appeared": 1,
        "id": "string",
        "layout": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentMessage.appeared` | number | Unix timestamp in milliseconds when the message appeared. |
| `currentMessage.id` | string | Vestaboard message identifier. |
| `currentMessage.layout` | string | Serialized layout matrix for the current board state. |

## Native endpoint

Through the native Vestaboard API, this operation is `GET /` (base URL `https://cloud.vestaboard.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/read-current-message.md) for the provider-specific parameters and requirements.

