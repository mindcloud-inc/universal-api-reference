# Walmart: List Fulfillment Centers

Provides a list of all the fulfillment centers

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-fulfillment-centers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-fulfillment-centers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/list-fulfillment-centers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeCalendarDayConfiguration` | boolean | no | Flag to specify if calendarDayConfiguration block will be included in the response. Allowed values are true or false. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customNodeId": "string",
      "distributorSupportedServices": [
        "string"
      ],
      "nodeType": "string",
      "postalAddress": {
        "addressLine1": "string",
        "city": "string",
        "country": "string",
        "postalCode": "string",
        "state": "string"
      },
      "shipNode": "string",
      "shipNodeName": "Ava Chen",
      "shippingDetails": [
        {
          "twoDayShipping": [
            {
              "carrierMethodName": "Ava Chen",
              "carrierMethodType": "string"
            }
          ]
        }
      ],
      "status": "string",
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customNodeId` | string |  |
| `distributorSupportedServices[]` | string |  |
| `nodeType` | string |  |
| `postalAddress.addressLine1` | string |  |
| `postalAddress.city` | string |  |
| `postalAddress.country` | string |  |
| `postalAddress.postalCode` | string |  |
| `postalAddress.state` | string |  |
| `shipNode` | string |  |
| `shipNodeName` | string |  |
| `shippingDetails[].twoDayShipping[].carrierMethodName` | string |  |
| `shippingDetails[].twoDayShipping[].carrierMethodType` | string |  |
| `status` | string |  |
| `timeZone` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/settings/shipping/shipnodes` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fulfillment-centers.md) for the provider-specific parameters and requirements.

