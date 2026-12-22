# fal.ai: Get Queue Size

Retrieves queue size for a fal.ai application.

```
POST https://connect.mindcloud.co/v2/universal/apps/falai/actions/get-queue-size/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a fal.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/falai/actions/get-queue-size/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "owner": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/falai/actions/get-queue-size/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "owner": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Serverless app name. |
| `owner` | string | yes | App owner name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "queue_size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `queue_size` | number |  |

## Native endpoint

Through the native fal.ai API, this operation is `GET /serverless/apps/:owner/:name/queue` (base URL `https://api.fal.ai/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-queue-size.md) for the provider-specific parameters and requirements.

