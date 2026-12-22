# Gelato: Get Catalog

Retrieves a product catalog from Gelato by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/gelato/actions/get-catalog/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gelato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gelato/actions/get-catalog/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "catalogUid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gelato/actions/get-catalog/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "catalogUid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `catalogUid` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "catalogUid": "string",
      "productAttributes": [
        {}
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `catalogUid` | string | Gelato catalog identifier. |
| `productAttributes` | array<object> | Available product attribute definitions for the catalog. |
| `title` | string | Catalog title. |

## Native endpoint

Through the native Gelato API, this operation is `GET https://product.gelatoapis.com/v3/catalogs/{{catalogUid}}` (base URL `https://order.gelatoapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-catalog.md) for the provider-specific parameters and requirements.

