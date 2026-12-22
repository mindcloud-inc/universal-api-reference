# Themeforest: Get Catalog Item

Retrieves details for an Envato catalog item.

```
POST https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-catalog-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Themeforest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-catalog-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-catalog-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Envato catalog item ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author_username": "Ava Chen",
      "id": 1,
      "name": "Ava Chen",
      "number_of_sales": 1,
      "site": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author_username` | string | Author username. |
| `id` | number | Envato item ID. |
| `name` | string | Item name. |
| `number_of_sales` | number | Item sales count. |
| `site` | string | Envato site. |
| `url` | string | Item URL. |

## Native endpoint

Through the native Themeforest API, this operation is `GET /v3/market/catalog/item` (base URL `https://api.envato.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-catalog-item.md) for the provider-specific parameters and requirements.

