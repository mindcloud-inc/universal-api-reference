# Gelato: Shipment Methods

Finds Gelato shipment methods by destination country.

```
POST https://connect.mindcloud.co/v2/universal/apps/gelato/actions/shipment-methods/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gelato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gelato/actions/shipment-methods/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gelato/actions/shipment-methods/run', {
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
| `country` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasTracking": true,
      "isBusiness": true,
      "isPrivate": true,
      "name": "Ava Chen",
      "shipmentMethodUid": "string",
      "supportedCountries": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hasTracking` | boolean | Whether tracking is available. |
| `isBusiness` | boolean | Whether the method supports business recipients. |
| `isPrivate` | boolean | Whether the method supports private recipients. |
| `name` | string | Shipment method display name. |
| `shipmentMethodUid` | string | Gelato shipment method identifier. |
| `supportedCountries` | array<string> | Countries supported by the shipment method. |
| `type` | string | Shipment method type. |

## Native endpoint

Through the native Gelato API, this operation is `GET https://shipment.gelatoapis.com/v1/shipment-methods` (base URL `https://order.gelatoapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/shipment-methods.md) for the provider-specific parameters and requirements.

