# Ventrata: Get Product

Retrieves a product from Ventrata.

```
POST https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ventrata `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ventrata/actions/get-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | Product identifier from Ventrata. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowFreesale": true,
      "availabilityRequired": true,
      "availabilityType": "string",
      "deliveryFormats": [
        "string"
      ],
      "deliveryMethods": [
        "string"
      ],
      "id": "string",
      "instantConfirmation": true,
      "instantDelivery": true,
      "internalName": "Ava Chen",
      "locale": "string",
      "options": [
        {
          "availabilityLocalDateStart": "2026-05-07T12:00:00.000Z",
          "availabilityLocalStartTimes": [
            "string"
          ],
          "default": true,
          "id": "string",
          "internalName": "Ava Chen",
          "units": [
            {
              "id": "string",
              "internalName": "Ava Chen",
              "type": "string"
            }
          ]
        }
      ],
      "redemptionMethod": "string",
      "settlementMethods": [
        "string"
      ],
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowFreesale` | boolean |  |
| `availabilityRequired` | boolean |  |
| `availabilityType` | string |  |
| `deliveryFormats[]` | string |  |
| `deliveryMethods[]` | string |  |
| `id` | string |  |
| `instantConfirmation` | boolean |  |
| `instantDelivery` | boolean |  |
| `internalName` | string |  |
| `locale` | string |  |
| `options[].availabilityLocalDateStart` | date |  |
| `options[].availabilityLocalStartTimes[]` | string |  |
| `options[].default` | boolean |  |
| `options[].id` | string |  |
| `options[].internalName` | string |  |
| `options[].units[].id` | string |  |
| `options[].units[].internalName` | string |  |
| `options[].units[].type` | string |  |
| `redemptionMethod` | string |  |
| `settlementMethods[]` | string |  |
| `timeZone` | string |  |

## Native endpoint

Through the native Ventrata API, this operation is `GET octo/products/:productId` (base URL `https://api.ventrata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

