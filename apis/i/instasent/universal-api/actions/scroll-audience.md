# Instasent: Scroll Audience



```
POST https://connect.mindcloud.co/v2/universal/apps/instasent/actions/scroll-audience/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instasent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instasent/actions/scroll-audience/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "project": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instasent/actions/scroll-audience/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "project": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `project` | string | yes | Instasent project uid. Use the uid value from List Projects, not the internal project id. |
| `root` | object | no | Audience filter tree to scroll. |
| `limit` | number | no | Maximum number of results to return per page. |
| `cursor` | string | no | Pagination cursor from the previous scroll response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entities": [
        {
          "attributesData": {},
          "createdAt": "string",
          "deletedAt": "string",
          "id": "string",
          "indexedAt": "string",
          "updatedAt": "string"
        }
      ],
      "metadata": {
        "cursor": "string",
        "limit": 1,
        "totalHits": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entities[].attributesData` | object | Audience contact attribute payload |
| `entities[].createdAt` | string | Audience contact creation timestamp |
| `entities[].deletedAt` | string | Audience contact deletion timestamp when soft-deleted |
| `entities[].id` | string | Audience contact identifier |
| `entities[].indexedAt` | string | Audience contact index timestamp |
| `entities[].updatedAt` | string | Audience contact last update timestamp |
| `metadata.cursor` | string | Cursor token for the next page, or null when no more results are available |
| `metadata.limit` | number | Maximum number of contacts returned in this page |
| `metadata.totalHits` | number | Total number of matching audience contacts |

## Native endpoint

Through the native Instasent API, this operation is `POST /project/:project/audience/scroll` (base URL `https://api.instasent.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/scroll-audience.md) for the provider-specific parameters and requirements.

