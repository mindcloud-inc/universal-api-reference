# Wasi: List Cities With Property

Retrieves cities with assigned properties from Wasi.

```
POST https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-cities-with-property/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wasi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-cities-with-property/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wasi/actions/list-cities-with-property/run', {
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
| `for_rent` | boolean | no | Only include rental inventory. |
| `for_sale` | boolean | no | Only include sale inventory. |
| `for_transfer` | boolean | no | Only include transfer inventory. |
| `property_type_id` | number | no | Limit cities to one property type. |
| `scope` | number | no | Choose which Wasi inventory scope to inspect. |
| `with_country` | boolean | no | Include country information when available. |
| `with_region` | boolean | no | Include region information when available. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "country_label": "string",
      "id_city": 1,
      "id_country": 1,
      "id_region": 1,
      "name": "Ava Chen",
      "region_label": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `country_label` | string | Country name when with_country=true. |
| `id_city` | number | Wasi city identifier. |
| `id_country` | number | Country identifier when with_country=true. |
| `id_region` | number | Region identifier when with_region=true. |
| `name` | string | City name. |
| `region_label` | string | Region name when with_region=true. |
| `total` | number | Property count for the city. |

## Native endpoint

Through the native Wasi API, this operation is `GET /location/cities-with-property` (base URL `https://api.wasi.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cities-with-property.md) for the provider-specific parameters and requirements.

