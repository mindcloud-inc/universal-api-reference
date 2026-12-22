# Dachser: Get Shipment History

Retrieves shipment history details from Dachser.

```
POST https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-shipment-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dachser `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-shipment-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dachser/actions/get-shipment-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingNumber` | string | yes | Shipment tracking number. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | no | Optional customer ID. |
| `acceptLanguage` | string | no | Optional language sent as the Accept-Language header. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "consignee": {},
      "consignor": {},
      "forwarder": {},
      "id": "string",
      "references": [
        {}
      ],
      "shipmentDate": "2026-05-07T12:00:00.000Z",
      "shipments": [
        {}
      ],
      "shipmentWeight": {},
      "ssccs": [
        "string"
      ],
      "status": [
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
| `consignee` | object |  |
| `consignor` | object |  |
| `forwarder` | object |  |
| `id` | string |  |
| `references` | array<object> |  |
| `shipmentDate` | date |  |
| `shipments` | array<object> |  |
| `shipmentWeight` | object |  |
| `ssccs` | array<string> |  |
| `status` | array<object> |  |

## Native endpoint

Through the native Dachser API, this operation is `GET /rest/v2/shipmenthistory` (base URL `https://api-gateway.dachser.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipment-history.md) for the provider-specific parameters and requirements.

