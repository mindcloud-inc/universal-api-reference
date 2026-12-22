# Lulu: Get Shipping Options

Retrieves shipping options from Lulu.

```
POST https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-shipping-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lulu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-shipping-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "lineItems[]": [
      {
        "quantity": 1,
        "page_count": 32,
        "pod_package_id": "0600X0900.BW.STD.PB.060UW444.MXX"
      }
    ],
    "shippingAddress": {
      "city": "Washington",
      "street1": "101 Independence Ave SE",
      "postcode": "20540",
      "state_code": "DC",
      "country_code": "US",
      "phone_number": "+12025550123"
    }
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lulu/actions/get-shipping-options/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "lineItems[]": [{"quantity":1,"page_count":32,"pod_package_id":"0600X0900.BW.STD.PB.060UW444.MXX"}],
      "shippingAddress": {"city":"Washington","street1":"101 Independence Ave SE","postcode":"20540","state_code":"DC","country_code":"US","phone_number":"+12025550123"}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `lineItems[]` | array | yes | Array of Lulu line items to price for shipping. Default: `[{"quantity":1,"page_count":32,"pod_package_id":"0600X0900.BW.STD.PB.060UW444.MXX"}]`. |
| `shippingAddress` | object | yes | Shipping address for the available shipping options lookup. Default: `{"city":"Washington","street1":"101 Independence Ave SE","postcode":"20540","state_code":"DC","country_code":"US","phone_number":"+12025550123"}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "businessOnly": true,
          "costExclTax": "string",
          "currency": "string",
          "homeOnly": true,
          "id": 1,
          "level": "string",
          "maxDeliveryDate": "string",
          "maxDispatchDate": "string",
          "minDeliveryDate": "string",
          "minDispatchDate": "string",
          "postboxOk": true,
          "totalDaysMax": 1,
          "totalDaysMin": 1,
          "traceable": true,
          "transitTime": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[]` | array<object> |  |
| `[].businessOnly` | boolean |  |
| `[].costExclTax` | string |  |
| `[].currency` | string |  |
| `[].homeOnly` | boolean |  |
| `[].id` | number |  |
| `[].level` | string |  |
| `[].maxDeliveryDate` | string |  |
| `[].maxDispatchDate` | string |  |
| `[].minDeliveryDate` | string |  |
| `[].minDispatchDate` | string |  |
| `[].postboxOk` | boolean |  |
| `[].totalDaysMax` | number |  |
| `[].totalDaysMin` | number |  |
| `[].traceable` | boolean |  |
| `[].transitTime` | number |  |

## Native endpoint

Through the native Lulu API, this operation is `POST /shipping-options/` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipping-options.md) for the provider-specific parameters and requirements.

