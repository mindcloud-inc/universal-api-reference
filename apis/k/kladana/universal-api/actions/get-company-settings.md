# Kladana: Get Company Settings

Retrieves company settings details from Kladana.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-company-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-company-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-company-settings/run', {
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
      "checkShippingStock": true,
      "country": {},
      "currency": {},
      "discountStrategy": "string",
      "meta": {},
      "priceTypes": [
        {}
      ],
      "shared": true,
      "updated": "2026-05-07T12:00:00.000Z",
      "vatEnabled": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkShippingStock` | boolean | Whether stock is checked on shipment. |
| `country` | object | Company country. |
| `currency` | object | Default company currency. |
| `discountStrategy` | string | Discount strategy. |
| `meta` | object | Kladana metadata reference. |
| `priceTypes` | array<object> | Configured price types. |
| `shared` | boolean | Whether shared access is enabled. |
| `updated` | date | Last update timestamp. |
| `vatEnabled` | boolean | Whether VAT accounting is enabled. |

## Native endpoint

Through the native Kladana API, this operation is `GET /context/companysettings` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-settings.md) for the provider-specific parameters and requirements.

