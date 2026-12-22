# Easyship: List Couriers

Retrieves a list of couriers from Easyship.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-couriers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easyship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-couriers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyship/actions/list-couriers/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "auth": {
        "errors": [
          {}
        ],
        "state": "string"
      },
      "easyshipCourier": true,
      "filteredAccountDetails": {
        "accountNumber": "string",
        "apiKey": "string",
        "siteId": "string"
      },
      "id": "string",
      "logoUrl": "https://example.com",
      "originCountryAlpha2": "string",
      "umbrellaName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auth` | object |  |
| `auth.errors` | array<object> |  |
| `auth.state` | string |  |
| `easyshipCourier` | boolean |  |
| `filteredAccountDetails` | object |  |
| `filteredAccountDetails.accountNumber` | string |  |
| `filteredAccountDetails.apiKey` | string |  |
| `filteredAccountDetails.siteId` | string |  |
| `id` | string |  |
| `logoUrl` | string |  |
| `originCountryAlpha2` | string |  |
| `umbrellaName` | string |  |

## Native endpoint

Through the native Easyship API, this operation is `GET /couriers` (base URL `https://public-api.easyship.com/2024-09`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-couriers.md) for the provider-specific parameters and requirements.

