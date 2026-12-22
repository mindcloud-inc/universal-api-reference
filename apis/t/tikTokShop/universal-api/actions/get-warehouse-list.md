# TikTok Shop: Get Warehouse List

This API retrieves all warehouse information associated with the seller. Warehouse information includes name, status, address, and other details.

```
POST https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-warehouse-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TikTok Shop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-warehouse-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-warehouse-list/run', {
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
| `shopCipher` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {
        "addressLine1": "string",
        "city": "string",
        "contactPerson": "string",
        "distict": "string",
        "fullAddress": "string",
        "phoneNumber": "string",
        "postalCode": "string",
        "region": "string",
        "regionCode": "string",
        "state": "string",
        "town": "string"
      },
      "effectStatus": "string",
      "entityId": "string",
      "id": "string",
      "isDefault": true,
      "name": "Ava Chen",
      "subType": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `address.addressLine1` | string |  |
| `address.city` | string |  |
| `address.contactPerson` | string |  |
| `address.distict` | string |  |
| `address.fullAddress` | string |  |
| `address.phoneNumber` | string |  |
| `address.postalCode` | string |  |
| `address.region` | string |  |
| `address.regionCode` | string |  |
| `address.state` | string |  |
| `address.town` | string |  |
| `effectStatus` | string |  |
| `entityId` | string |  |
| `id` | string |  |
| `isDefault` | boolean |  |
| `name` | string |  |
| `subType` | string |  |
| `type` | string |  |

## Native endpoint

Through the native TikTok Shop API, this operation is `GET logistics/202309/warehouses` (base URL `https://open-api.tiktokglobalshop.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-warehouse-list.md) for the provider-specific parameters and requirements.

