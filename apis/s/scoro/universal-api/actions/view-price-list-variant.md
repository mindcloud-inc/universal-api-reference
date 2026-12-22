# Scoro: View Price List Variant

Retrieves price list variant details from Scoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-price-list-variant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-price-list-variant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoro/actions/view-price-list-variant/run', {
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
| `id` | string | no | Scoro local price list ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_date": "string",
      "currency": "string",
      "id": 1,
      "modified_date": "string",
      "name": "Ava Chen",
      "price_list_id": 1,
      "role_prices": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_date` | string |  |
| `currency` | string |  |
| `id` | number |  |
| `modified_date` | string |  |
| `name` | string |  |
| `price_list_id` | number |  |
| `role_prices` | array<object> |  |

## Native endpoint

Through the native Scoro API, this operation is `POST localPriceLists/view/:id` (base URL `{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-price-list-variant.md) for the provider-specific parameters and requirements.

