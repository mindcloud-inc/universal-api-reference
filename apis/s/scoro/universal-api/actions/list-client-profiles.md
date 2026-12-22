# Scoro: List Client Profiles

Retrieves client profiles from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/list-client-profiles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/list-client-profiles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/list-client-profiles/run', {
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
      "created_date": {},
      "currency": "string",
      "deadline_days": 1,
      "discount": "string",
      "fine": "string",
      "id": 1,
      "modified_date": {},
      "name": "Ava Chen",
      "payment_type": "string",
      "price_list_id": 1,
      "vat_code_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_date` | object | Created timestamp. |
| `currency` | string | Currency. |
| `deadline_days` | number | Default deadline in days. |
| `discount` | string | Default discount. |
| `fine` | string | Late fine settings. |
| `id` | number | Client profile ID. |
| `modified_date` | object | Modified timestamp. |
| `name` | string | Client profile name. |
| `payment_type` | string | Payment type. |
| `price_list_id` | number | Price list ID. |
| `vat_code_id` | number | VAT code ID. |

## Native endpoint

Through the native Scoro API, this operation is `POST clientProfiles/list` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-client-profiles.md) for the provider-specific parameters and requirements.

