# Weberlo: Create Channel

Creates a new channel in Weberlo.

```
POST https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/create-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Weberlo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/create-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Affiliate Channel",
    "icon": "https://example.com/channel.png"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weberlo/actions/create-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Affiliate Channel",
      "icon": "https://example.com/channel.png"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Channel name. Example: `Affiliate Channel`. |
| `icon` | string | yes | Channel icon URL. Example: `https://example.com/channel.png`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "icon": "string",
      "id": "string",
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `icon` | string |  |
| `id` | string |  |
| `name` | string |  |
| `updatedAt` | date |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Weberlo API, this operation is `POST /channel` (base URL `https://connect.weberlo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-channel.md) for the provider-specific parameters and requirements.

