# Scoro: View VAT Code

Retrieves VAT code details from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-vat-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-vat-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-vat-code/run', {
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
| `id` | string | no | Scoro VAT code ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "is_active": 1,
      "is_not_applicable": 1,
      "is_purchases": 1,
      "is_sales": 1,
      "percent": 1,
      "vat_code": "string",
      "vat_code_id": 1,
      "vat_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `is_active` | number |  |
| `is_not_applicable` | number |  |
| `is_purchases` | number |  |
| `is_sales` | number |  |
| `percent` | number |  |
| `vat_code` | string |  |
| `vat_code_id` | number |  |
| `vat_name` | string |  |

## Native endpoint

Through the native Scoro API, this operation is `POST vatCodes/view/:id` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-vat-code.md) for the provider-specific parameters and requirements.

