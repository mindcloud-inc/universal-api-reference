# Tiliter: Get Product Sample

Retrieves a product sample from the Tiliter Recognition API.

```
POST https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/get-product-sample/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tiliter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/get-product-sample/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string",
    "sampleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/get-product-sample/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string",
      "sampleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes |  |
| `sampleId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customerCode": "string",
      "id": "string",
      "productId": "string",
      "request": {
        "backgroundType": "string",
        "cameraType": "string",
        "collectorEmail": "ava@example.com",
        "deviceId": "string",
        "images": [
          {
            "cameraType": "string",
            "captureTime": "2026-05-07T12:00:00.000Z",
            "image": "string"
          }
        ],
        "product": {
          "archetypeId": "string",
          "archetypeName": "Ava Chen",
          "department": "string",
          "optionalAttributes": [
            "string"
          ],
          "productId": "string",
          "productName": "Ava Chen",
          "recognitionEnabled": true,
          "requiredAttributes": [
            "string"
          ]
        },
        "sampleType": "string",
        "weightGrams": 1
      },
      "requestMetadata": {
        "customerCode": "string",
        "requesterIp": "string",
        "requestReceiptTimestamp": "2026-05-07T12:00:00.000Z"
      },
      "sampleType": "string",
      "snapshotType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customerCode` | string |  |
| `id` | string |  |
| `productId` | string |  |
| `request` | object |  |
| `request.backgroundType` | string |  |
| `request.cameraType` | string |  |
| `request.collectorEmail` | string |  |
| `request.deviceId` | string |  |
| `request.images` | array<object> |  |
| `request.images[].cameraType` | string |  |
| `request.images[].captureTime` | date |  |
| `request.images[].image` | string |  |
| `request.product` | object |  |
| `request.product.archetypeId` | string |  |
| `request.product.archetypeName` | string |  |
| `request.product.department` | string |  |
| `request.product.optionalAttributes` | array |  |
| `request.product.productId` | string |  |
| `request.product.productName` | string |  |
| `request.product.recognitionEnabled` | boolean |  |
| `request.product.requiredAttributes` | array |  |
| `request.sampleType` | string |  |
| `request.weightGrams` | number |  |
| `requestMetadata` | object |  |
| `requestMetadata.customerCode` | string |  |
| `requestMetadata.requesterIp` | string |  |
| `requestMetadata.requestReceiptTimestamp` | date |  |
| `sampleType` | string |  |
| `snapshotType` | string |  |

## Native endpoint

Through the native Tiliter API, this operation is `GET /products/:product_id/samples/:sample_id` (base URL `https://recognition.services.tiliter.com/v1/15`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-sample.md) for the provider-specific parameters and requirements.

