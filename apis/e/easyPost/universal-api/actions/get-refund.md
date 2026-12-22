# EasyPost: Get Refund

Retrieves details for a refund from EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-refund/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-refund/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-refund/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | EasyPost Refund ID, beginning with rfnd_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "mode": "string",
      "object": "string",
      "shipmentId": "string",
      "status": "string",
      "trackingCode": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `mode` | string |  |
| `object` | string |  |
| `shipmentId` | string |  |
| `status` | string |  |
| `trackingCode` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native EasyPost API, this operation is `GET /refunds/:id` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-refund.md) for the provider-specific parameters and requirements.

