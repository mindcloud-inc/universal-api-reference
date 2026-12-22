# Dolibarr: Get Company Setup

Retrieves company properties from Dolibarr.

```
POST https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-company-setup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dolibarr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-company-setup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dolibarr/actions/get-company-setup/run', {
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
      "address": "string",
      "country_code": "string",
      "country_id": 1,
      "currency_code": "string",
      "email": "ava@example.com",
      "entity": 1,
      "id": 1,
      "module": "string",
      "name": "Ava Chen",
      "phone": "string",
      "status": 1,
      "town": "string",
      "url": "https://example.com",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Company address. |
| `country_code` | string | Country code. |
| `country_id` | number | Country id. |
| `currency_code` | string | Company currency code. |
| `email` | string | Company email. |
| `entity` | number | Dolibarr entity id. |
| `id` | number | Company setup id. |
| `module` | string | Dolibarr module owning this object. |
| `name` | string | Company name. |
| `phone` | string | Company phone. |
| `status` | number | Company status. |
| `town` | string | Town/city. |
| `url` | string | Company website URL. |
| `zip` | string | Postal code. |

## Native endpoint

Through the native Dolibarr API, this operation is `GET /setup/company` (base URL `https://mindcloud-dolibarr-0421.with7.dolicloud.com/api/index.php`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-setup.md) for the provider-specific parameters and requirements.

