# QStash: Get Queue

Retrieves a queue from QStash by name.

```
POST https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-queue/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QStash `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-queue/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "queueName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qStash/actions/get-queue/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "queueName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `queueName` | string | yes | Name of the queue to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "lag": 1,
      "name": "Ava Chen",
      "parallelism": 1,
      "paused": true,
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `lag` | number |  |
| `name` | string |  |
| `parallelism` | number |  |
| `paused` | boolean |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native QStash API, this operation is `GET /v2/queues/:queueName` (base URL `https://qstash-eu-central-1.upstash.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-queue.md) for the provider-specific parameters and requirements.

