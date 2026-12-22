# Shipcloud: Get Tracker

Retrieves a tracker from Shipcloud by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-tracker/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipcloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-tracker/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipcloud/actions/get-tracker/run', {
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
| `id` | string | yes | The Shipcloud tracker identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrier": "string",
      "carrier_tracking_no": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "from": {},
      "id": "string",
      "last_polling_at": "2026-05-07T12:00:00.000Z",
      "next_polling_at": "2026-05-07T12:00:00.000Z",
      "shipment_id": "string",
      "status": "string",
      "to": {},
      "tracking_events": [
        {}
      ],
      "tracking_status_updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrier` | string |  |
| `carrier_tracking_no` | string |  |
| `created_at` | date |  |
| `from` | object |  |
| `id` | string |  |
| `last_polling_at` | date |  |
| `next_polling_at` | date |  |
| `shipment_id` | string |  |
| `status` | string |  |
| `to` | object |  |
| `tracking_events` | array<object> |  |
| `tracking_status_updated_at` | date |  |

## Native endpoint

Through the native Shipcloud API, this operation is `GET /trackers/:id` (base URL `https://api.shipcloud.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracker.md) for the provider-specific parameters and requirements.

