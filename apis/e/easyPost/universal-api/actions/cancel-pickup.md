# EasyPost: Cancel Pickup

Cancels an existing pickup in EasyPost.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/cancel-pickup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyPost `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/cancel-pickup/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyPost/actions/cancel-pickup/run', {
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
| `id` | string | yes | EasyPost Pickup ID, beginning with pickup_. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "confirmation": "string",
      "id": "string",
      "maxDatetime": "2026-05-07T12:00:00.000Z",
      "minDatetime": "2026-05-07T12:00:00.000Z",
      "mode": "string",
      "object": "string",
      "pickupRates": [
        {}
      ],
      "reference": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confirmation` | string |  |
| `id` | string |  |
| `maxDatetime` | date |  |
| `minDatetime` | date |  |
| `mode` | string |  |
| `object` | string |  |
| `pickupRates` | array<object> |  |
| `reference` | string |  |
| `status` | string |  |

## Native endpoint

Through the native EasyPost API, this operation is `POST /pickups/:id/cancel` (base URL `https://api.easypost.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-pickup.md) for the provider-specific parameters and requirements.

