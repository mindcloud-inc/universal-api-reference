# Expiration Reminder: List Files Related to Expiration Items

Retrieves files for expiration items from Expiration Reminder.

```
POST https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/list-files-related-to-expiration-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expiration Reminder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/list-files-related-to-expiration-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expirationReminder/actions/list-files-related-to-expiration-items/run', {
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
      "content": "string",
      "contentLegth": 1,
      "contentType": "string",
      "created": "string",
      "entityId": "string",
      "entityType": "string",
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string |  |
| `contentLegth` | number |  |
| `contentType` | string |  |
| `created` | string |  |
| `entityId` | string |  |
| `entityType` | string |  |
| `id` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Expiration Reminder API, this operation is `GET /v1/attachments/expirationitem` (base URL `https://api.expirationreminder.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-files-related-to-expiration-items.md) for the provider-specific parameters and requirements.

