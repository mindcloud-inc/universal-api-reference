# VAT Comply: List VAT Rates

Retrieves VAT rates from VAT Comply.

```
POST https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/list-vat-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VAT Comply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/list-vat-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vATComply/actions/list-vat-rates/run', {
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
| `countryCode` | string | no | Filter by EU member state code, for example DE or FR. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country_code": "string",
      "country_name": "Ava Chen",
      "currency": "string",
      "member_state": true,
      "parking_rate": 1,
      "rate_categories": {},
      "rate_comments": {},
      "reduced_rates": [
        1
      ],
      "standard_rate": 1,
      "super_reduced_rate": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country_code` | string |  |
| `country_name` | string |  |
| `currency` | string |  |
| `member_state` | boolean |  |
| `parking_rate` | number |  |
| `rate_categories` | object |  |
| `rate_comments` | object |  |
| `reduced_rates` | array<number> |  |
| `standard_rate` | number |  |
| `super_reduced_rate` | number |  |

## Native endpoint

Through the native VAT Comply API, this operation is `GET /vat_rates` (base URL `https://api.vatcomply.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vat-rates.md) for the provider-specific parameters and requirements.

