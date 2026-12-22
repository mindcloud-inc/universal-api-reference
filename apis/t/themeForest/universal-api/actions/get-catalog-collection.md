# Themeforest: Get Catalog Collection

Retrieves details for an Envato catalog collection.

```
POST https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-catalog-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Themeforest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-catalog-collection/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-catalog-collection/run', {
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
| `id` | number | yes | Envato catalog collection ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Collection result page number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collection": {},
      "items": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collection` | object | Collection details. |
| `items` | array<object> | Items in the collection. |
| `pagination` | object | Pagination details. |

## Native endpoint

Through the native Themeforest API, this operation is `GET /v3/market/catalog/collection` (base URL `https://api.envato.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-catalog-collection.md) for the provider-specific parameters and requirements.

