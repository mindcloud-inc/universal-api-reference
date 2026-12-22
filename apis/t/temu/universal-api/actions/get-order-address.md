# Temu: Get Order Address

Retrieve shipping address information for a specific order.

```
POST https://connect.mindcloud.co/v2/universal/apps/temu/actions/get-order-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Temu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/temu/actions/get-order-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "parentOrderSn": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/temu/actions/get-order-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "parentOrderSn": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `parentOrderSn` | string | yes | The parent order serial number - 'parentOrderSn' |

## Response

```json
{
  "success": true,
  "data": [
    {
      "addressLine1": "string",
      "addressLine2": "string",
      "addressLine3": {},
      "addressLineAll": "string",
      "backupMobile": {},
      "mail": "string",
      "mobile": "string",
      "postCode": "string",
      "receiptAdditionalName": {},
      "receiptName": "Ava Chen",
      "regionName1": "Ava Chen",
      "regionName2": "Ava Chen",
      "regionName3": "Ava Chen",
      "regionName4": {},
      "taxCode": {},
      "warning": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `addressLine1` | string |  |
| `addressLine2` | string |  |
| `addressLine3` | object |  |
| `addressLineAll` | string |  |
| `backupMobile` | object |  |
| `mail` | string |  |
| `mobile` | string |  |
| `postCode` | string |  |
| `receiptAdditionalName` | object |  |
| `receiptName` | string |  |
| `regionName1` | string |  |
| `regionName2` | string |  |
| `regionName3` | string |  |
| `regionName4` | object |  |
| `taxCode` | object |  |
| `warning` | object |  |

## Native endpoint

Through the native Temu API, this operation is `POST /router` (base URL `https://openapi-b-us.temu.com/openapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-address.md) for the provider-specific parameters and requirements.

