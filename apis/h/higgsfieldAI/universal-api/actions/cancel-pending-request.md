# Higgsfield AI: Cancel Pending Request

Cancels a pending generation request in Higgsfield AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/higgsfieldAI/actions/cancel-pending-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Higgsfield AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/higgsfieldAI/actions/cancel-pending-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/higgsfieldAI/actions/cancel-pending-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Queued Higgsfield request UUID to cancel. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "request_id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string |  |
| `request_id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Higgsfield AI API, this operation is `POST /requests/{requestId}/cancel` (base URL `https://platform.higgsfield.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-pending-request.md) for the provider-specific parameters and requirements.

