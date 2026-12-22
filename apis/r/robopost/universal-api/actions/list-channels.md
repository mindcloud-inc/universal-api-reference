# Robopost: List Channels

Retrieves channels from Robopost.

```
POST https://connect.mindcloud.co/v2/universal/apps/robopost/actions/list-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Robopost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/robopost/actions/list-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/robopost/actions/list-channels/run', {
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
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "logoUrl": "https://example.com",
      "metadata": {},
      "mustReconnect": true,
      "name": "Ava Chen",
      "socialNetwork": "string",
      "socialObjectId": "string",
      "socialObjectType": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Creation timestamp. |
| `id` | string | Channel ID. |
| `logoUrl` | string | Channel logo URL. |
| `metadata` | object | Additional channel metadata. |
| `mustReconnect` | boolean | Whether the channel must be reconnected. |
| `name` | string | Channel display name. |
| `socialNetwork` | string | Connected social network. |
| `socialObjectId` | string | Provider object ID. |
| `socialObjectType` | string | Channel object type. |
| `updatedAt` | date | Last update timestamp. |

## Native endpoint

Through the native Robopost API, this operation is `GET /channels/` (base URL `https://public-api.robopost.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-channels.md) for the provider-specific parameters and requirements.

