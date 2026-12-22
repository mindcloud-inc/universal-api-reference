# BoothBook: Get Account

Retrieves account details from BoothBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BoothBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boothBook/actions/get-account/run', {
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
      "affiliate": "string",
      "business_address": "string",
      "business_admin": "string",
      "business_country": "string",
      "business_name": "Ava Chen",
      "business_postcode": "string",
      "business_timezone": "string",
      "business_website": "string",
      "currency_code": "string",
      "currency_sign": "string",
      "is_paid": 1,
      "plan": "string",
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affiliate` | string |  |
| `business_address` | string |  |
| `business_admin` | string |  |
| `business_country` | string |  |
| `business_name` | string |  |
| `business_postcode` | string |  |
| `business_timezone` | string |  |
| `business_website` | string |  |
| `currency_code` | string |  |
| `currency_sign` | string |  |
| `is_paid` | number |  |
| `plan` | string |  |
| `result` | string | BoothBook result status. |

## Native endpoint

Through the native BoothBook API, this operation is `POST /api/v1/get/account` (base URL `https://mindcloud.boothbook.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

