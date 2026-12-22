# Bookvault: List Promo Codes

Retrieves promotional codes from Bookvault.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-promo-codes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-promo-codes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-promo-codes/run', {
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
      "Category": "string",
      "PromoCode": "string",
      "PromoEnd": "string",
      "PromoID": 1,
      "PromoStart": "string",
      "PromoType": "string",
      "PromoValue": 1,
      "UsageLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Category` | string |  |
| `PromoCode` | string |  |
| `PromoEnd` | string |  |
| `PromoID` | number |  |
| `PromoStart` | string |  |
| `PromoType` | string |  |
| `PromoValue` | number |  |
| `UsageLimit` | number |  |

## Native endpoint

Through the native Bookvault API, this operation is `GET /Promos` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-promo-codes.md) for the provider-specific parameters and requirements.

