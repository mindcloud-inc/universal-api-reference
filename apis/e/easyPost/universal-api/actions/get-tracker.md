# EasyPost: Get Tracker

Retrieves details for a tracker from EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-tracker/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-tracker/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/get-tracker/run', {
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
| `id` | string | yes | EasyPost Tracker ID, beginning with trk_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "id": "string",
      "mode": "string",
      "object": "string",
      "publicUrl": "https://example.com",
      "status": "string",
      "statusDetail": "string",
      "trackingCode": "string",
      "trackingDetails": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `id` | string |  |
| `mode` | string |  |
| `object` | string |  |
| `publicUrl` | string |  |
| `status` | string |  |
| `statusDetail` | string |  |
| `trackingCode` | string |  |
| `trackingDetails` | array<object> |  |

## Native endpoint

Through the native EasyPost API, this operation is `GET /trackers/:id` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracker.md) for the provider-specific parameters and requirements.

