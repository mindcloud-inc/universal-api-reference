# Late: Get Next Queue Slot



```
POST https://connect.mindcloud.co/v2/universal/apps/late/actions/get-next-queue-slot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Late `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/late/actions/get-next-queue-slot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/late/actions/get-next-queue-slot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profileId` | string | yes |  |
| `queueId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nextSlot": "2026-05-07T12:00:00.000Z",
      "profileId": "string",
      "queueId": "string",
      "queueName": "Ava Chen",
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextSlot` | date | Next queue slot timestamp. |
| `profileId` | string | Profile identifier. |
| `queueId` | string | Queue identifier. |
| `queueName` | string | Queue name. |
| `timezone` | string | Timezone used for the queue. |

## Native endpoint

Through the native Late API, this operation is `GET /queue/next-slot` (base URL `https://zernio.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-next-queue-slot.md) for the provider-specific parameters and requirements.

