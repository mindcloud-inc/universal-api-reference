# updown.io: List Recipients

Retrieves all alert recipients from updown.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-recipients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a updown.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-recipients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-recipients/run', {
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
      "id": "string",
      "name": "Ava Chen",
      "type": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Recipient identifier. |
| `name` | string | Recipient display name. |
| `type` | string | Recipient channel type. |
| `value` | string | Recipient destination value. |

## Native endpoint

Through the native updown.io API, this operation is `GET /recipients` (base URL `https://updown.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recipients.md) for the provider-specific parameters and requirements.

