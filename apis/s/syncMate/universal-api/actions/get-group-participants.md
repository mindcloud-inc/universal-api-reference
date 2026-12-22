# SyncMate: Get Group Participants



```
POST https://connect.mindcloud.co/v2/universal/apps/syncMate/actions/get-group-participants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SyncMate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syncMate/actions/get-group-participants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "120363187342663706@g.us"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syncMate/actions/get-group-participants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "120363187342663706@g.us"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupId` | string | yes | Full WhatsApp group identifier ending in @g.us. Example: `120363187342663706@g.us`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string",
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `message` | string |  |
| `status` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native SyncMate API, this operation is `GET /api/group/:groupId` (base URL `https://app.assistro.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group-participants.md) for the provider-specific parameters and requirements.

