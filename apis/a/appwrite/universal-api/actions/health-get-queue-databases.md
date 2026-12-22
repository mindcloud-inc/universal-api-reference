# Appwrite: Get databases queue

Retrieves Appwrite databases queue metrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/health-get-queue-databases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Appwrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/health-get-queue-databases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/health-get-queue-databases/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | no | Queue name for which to check the queue size |
| `threshold` | number | no | Queue size threshold. When hit (equal or higher), endpoint returns server error. Default value is 5000. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `size` | number | Amount of actions in the queue. |

## Native endpoint

Through the native Appwrite API, this operation is `GET /health/queue/databases` (base URL `https://cloud.appwrite.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/health-get-queue-databases.md) for the provider-specific parameters and requirements.

