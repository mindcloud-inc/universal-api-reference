# eBay: List Inventory Locations

Retrieves all defined details for every inventory location associated with the authenticated seller's account.

```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-inventory-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-inventory-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-inventory-locations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "fullAddress": "string",
      "location": {
        "address": {
          "city": "string",
          "country": "string",
          "postalCode": "string",
          "stateOrProvince": "string"
        },
        "locationId": "string"
      },
      "locationTypes": [
        "string"
      ],
      "merchantLocationKey": "string",
      "merchantLocationStatus": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `fullAddress` | string |  |
| `location.address.city` | string |  |
| `location.address.country` | string |  |
| `location.address.postalCode` | string |  |
| `location.address.stateOrProvince` | string |  |
| `location.locationId` | string |  |
| `locationTypes[]` | string |  |
| `merchantLocationKey` | string |  |
| `merchantLocationStatus` | string |  |
| `name` | string |  |

## Native endpoint

Through the native eBay API, this operation is `GET sell/inventory/v1/location` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-inventory-locations.md) for the provider-specific parameters and requirements.

