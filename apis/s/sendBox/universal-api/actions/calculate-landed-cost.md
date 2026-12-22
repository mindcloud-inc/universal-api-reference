# SendBox: Calculate Landed Cost



```
POST https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/calculate-landed-cost/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SendBox `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/calculate-landed-cost/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channel_code": "api",
    "customs_option": "string",
    "destination": {},
    "dimension": {},
    "incoming_option": "string",
    "items": {},
    "origin": {},
    "package_type": "string",
    "pickup_date": "2026-05-07T12:00:00.000Z",
    "region": "string",
    "service_code": "string",
    "service_type": "string",
    "total_value": 1,
    "weight": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sendBox/actions/calculate-landed-cost/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channel_code": "api",
      "customs_option": "string",
      "destination": {},
      "dimension": {},
      "incoming_option": "string",
      "items": {},
      "origin": {},
      "package_type": "string",
      "pickup_date": "2026-05-07T12:00:00.000Z",
      "region": "string",
      "service_code": "string",
      "service_type": "string",
      "total_value": 1,
      "weight": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `callback_url` | string | no | Webhook URL for tracking updates. |
| `channel_code` | string | yes | Channel the request is being made from; set to api. Default: `api`. |
| `customs_option` | string | yes | Customs options. |
| `destination` | object | yes | Recipient details object. |
| `dimension` | object | yes | Dimension details object. |
| `incoming_option` | string | yes | Incoming option; pickup or drop off. |
| `items` | list<object> | yes | Array of shipment item objects. |
| `origin` | object | yes | Sender details object. |
| `package_type` | string | yes | Package type. |
| `pickup_date` | date | yes | Date package is picked up. |
| `region` | string | yes | Region the shipment is being shipped from. |
| `service_code` | string | yes | Can be international, nation-wide, or local. |
| `service_type` | string | yes | Service type. |
| `total_value` | number | yes | Value of shipment. |
| `weight` | number | yes | Weight of package. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "customs_option": "string",
      "destination": {},
      "dimension": {},
      "entity_id": "string",
      "estimate": {},
      "incoming_option": "string",
      "instance_id": "string",
      "items": [
        {}
      ],
      "origin": {},
      "package_type": "string",
      "pickup_date": "2026-05-07T12:00:00.000Z",
      "region": "string",
      "service_code": "string",
      "service_type": "string",
      "total_value": 1,
      "user_id": "string",
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `customs_option` | string |  |
| `destination` | object |  |
| `dimension` | object |  |
| `entity_id` | string |  |
| `estimate` | object |  |
| `incoming_option` | string |  |
| `instance_id` | string |  |
| `items` | array<object> |  |
| `origin` | object |  |
| `package_type` | string |  |
| `pickup_date` | date |  |
| `region` | string |  |
| `service_code` | string |  |
| `service_type` | string |  |
| `total_value` | number |  |
| `user_id` | string |  |
| `weight` | number |  |

## Native endpoint

Through the native SendBox API, this operation is `POST /shipping/landed_cost_estimate` (base URL `https://live.sendbox.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/calculate-landed-cost.md) for the provider-specific parameters and requirements.

