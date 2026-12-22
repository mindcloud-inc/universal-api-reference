# WhatsBox: List Channels

Retrieves connected WhatsApp phone numbers from WhatsBox.

```
POST https://connect.mindcloud.co/v2/universal/apps/whatsBox/actions/list-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhatsBox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whatsBox/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whatsBox/actions/list-channels/run', {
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
      "channelLabel": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "displayPhoneNumber": "string",
      "id": "string",
      "phoneNumber": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedBy": "string",
      "verifiedName": "Ava Chen",
      "wabaId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelLabel` | string |  |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `displayPhoneNumber` | string |  |
| `id` | string |  |
| `phoneNumber` | string |  |
| `updatedAt` | date |  |
| `updatedBy` | string |  |
| `verifiedName` | string |  |
| `wabaId` | string |  |

## Native endpoint

Through the native WhatsBox API, this operation is `GET /channels` (base URL `https://api.whatsbox.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channels.md) for the provider-specific parameters and requirements.

