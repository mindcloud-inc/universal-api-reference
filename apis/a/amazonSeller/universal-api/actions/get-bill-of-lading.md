# Amazon Seller: Get Bill of Lading

Retrieves a shipment bill of lading from Amazon Seller.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-bill-of-lading/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazon Seller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-bill-of-lading/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shipmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-bill-of-lading/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shipmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shipmentId` | string | yes | A shipment identifier originally returned by the `Create Inbound ShipmentPlan` operation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "downloadURL": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `downloadURL` | string |  |

## Native endpoint

Through the native Amazon Seller API, this operation is `GET fba/inbound/v0/shipments/:shipmentId/billOfLading` (base URL `https://{{credentials.environment}}-{{credentials.region}}.amazon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bill-of-lading.md) for the provider-specific parameters and requirements.

