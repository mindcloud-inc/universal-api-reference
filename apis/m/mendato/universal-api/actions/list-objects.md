# Mendato: List Objects



```
POST https://connect.mindcloud.co/v2/universal/apps/mendato/actions/list-objects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mendato `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mendato/actions/list-objects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mendato/actions/list-objects/run', {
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
| `variables` | object | no | GraphQL variables object for the Mendato objects query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "objects": {
        "edges": [
          {
            "node": {
              "city": "string",
              "createdAt": "2026-05-07T12:00:00.000Z",
              "email": "ava@example.com",
              "id": "string",
              "name": "Ava Chen",
              "number": 1,
              "phone": "string",
              "streetAddress": "string",
              "zip": "string"
            }
          }
        ],
        "pageInfo": {
          "endCursor": "string",
          "hasNextPage": true,
          "hasPreviousPage": true,
          "startCursor": "string"
        },
        "totalCount": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `objects.edges[].node.city` | string |  |
| `objects.edges[].node.createdAt` | date |  |
| `objects.edges[].node.email` | string |  |
| `objects.edges[].node.id` | string |  |
| `objects.edges[].node.name` | string |  |
| `objects.edges[].node.number` | number |  |
| `objects.edges[].node.phone` | string |  |
| `objects.edges[].node.streetAddress` | string |  |
| `objects.edges[].node.zip` | string |  |
| `objects.pageInfo.endCursor` | string |  |
| `objects.pageInfo.hasNextPage` | boolean |  |
| `objects.pageInfo.hasPreviousPage` | boolean |  |
| `objects.pageInfo.startCursor` | string |  |
| `objects.totalCount` | number |  |

## Native endpoint

Through the native Mendato API, this operation is `POST /graphql` (base URL `https://api.mendato.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-objects.md) for the provider-specific parameters and requirements.

