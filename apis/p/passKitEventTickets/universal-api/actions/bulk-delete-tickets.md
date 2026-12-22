# PassKit Event Tickets: Bulk Delete Tickets

Deletes multiple tickets from PassKit.

```
POST https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/bulk-delete-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PassKit Event Tickets `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/bulk-delete-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passKitEventTickets/actions/bulk-delete-tickets/run', {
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
      "deleted": true,
      "deletedCount": 1,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `deletedCount` | number |  |
| `message` | string |  |

## Native endpoint

Through the native PassKit Event Tickets API, this operation is `DELETE /eventTickets/bulk` (base URL `https://api.pub2.passkit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/bulk-delete-tickets.md) for the provider-specific parameters and requirements.

