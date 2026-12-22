# Chargeflow: Get Removal Request Status

Retrieves a data removal request status from Chargeflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeflow/actions/get-removal-request-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chargeflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeflow/actions/get-removal-request-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeflow/actions/get-removal-request-status/run', {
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
| `requestId` | string | yes | The Chargeflow removal request ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chargeflow_id": "string",
      "created_at": "string",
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
| `chargeflow_id` | string |  |
| `created_at` | string |  |
| `request_id` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Chargeflow API, this operation is `GET /data-subject/removal/{requestId}` (base URL `https://api.chargeflow.io/public/2025-04-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-removal-request-status.md) for the provider-specific parameters and requirements.

