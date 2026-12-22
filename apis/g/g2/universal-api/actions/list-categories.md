# G2: List Categories

Retrieves categories from G2.

```
POST https://connect.mindcloud.co/v2/universal/apps/g2/actions/list-categories/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a G2 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/g2/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/g2/actions/list-categories/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fieldsCategories[]` | array<string> | no |  |
| `filterCreatedAtGt` | date | no |  |
| `filterCreatedAtLt` | date | no |  |
| `filterNameCont` | string | no |  |
| `filterNameEq` | string | no |  |
| `filterSlugCont` | string | no |  |
| `filterSlugEq` | string | no |  |
| `filterUpdatedAtGt` | date | no |  |
| `filterUpdatedAtLt` | date | no |  |
| `include[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "description": "string",
        "name": "Ava Chen",
        "slug": "string",
        "updatedAt": "string",
        "uuid": "string"
      },
      "id": "string",
      "relationships": {
        "ancestors": {
          "data": [
            {
              "id": "string",
              "type": "string"
            }
          ]
        },
        "parent": {
          "data": {
            "id": "string",
            "type": "string"
          }
        },
        "products": {
          "data": [
            {
              "id": "string",
              "type": "string"
            }
          ]
        }
      },
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.description` | string |  |
| `attributes.name` | string |  |
| `attributes.slug` | string |  |
| `attributes.updatedAt` | string |  |
| `attributes.uuid` | string |  |
| `id` | string |  |
| `relationships.ancestors.data[].id` | string |  |
| `relationships.ancestors.data[].type` | string |  |
| `relationships.parent.data.id` | string |  |
| `relationships.parent.data.type` | string |  |
| `relationships.products.data[].id` | string |  |
| `relationships.products.data[].type` | string |  |
| `type` | string |  |

## Native endpoint

Through the native G2 API, this operation is `GET /api/v2/categories` (base URL `https://data.g2.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-categories.md) for the provider-specific parameters and requirements.

