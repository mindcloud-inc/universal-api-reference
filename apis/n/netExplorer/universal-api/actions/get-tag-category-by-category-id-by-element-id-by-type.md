# NetExplorer: Get Category



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-tag-category-by-category-id-by-element-id-by-type/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-tag-category-by-category-id-by-element-id-by-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categoryId": "string",
    "elementId": "string",
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-tag-category-by-category-id-by-element-id-by-type/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categoryId": "string",
      "elementId": "string",
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | string | yes |  |
| `elementId` | string | yes |  |
| `type` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "id": 1,
      "name": "Ava Chen",
      "nbTags": 1,
      "primaryColor": "string",
      "secondaryColor": "string",
      "tags": "string",
      "tertiaryColor": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string | Nom de la couleur de la catégorie |
| `id` | number | Identifiant numérique unique de la catégorie |
| `name` | string | Nom de la catégorie |
| `nbTags` | number | Nombre de tag présent dans la catégorie |
| `primaryColor` | string | Code couleur primaire de la catégorie (code HEX) |
| `secondaryColor` | string | Code couleur secondaire de la catégorie (code HEX) |
| `tags` | string | Contient les tags de la catégorie[ // Objets Tag { "id": 1, "name": "un tag", ... }, ... ] |
| `tertiaryColor` | string | Code couleur tertiaire de la catégorie (code HEX) |

## Native endpoint

Through the native NetExplorer API, this operation is `GET /tag/category/:categoryId/:elementId/:type` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tag-category-by-category-id-by-element-id-by-type.md) for the provider-specific parameters and requirements.

