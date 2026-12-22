# ClassDo: List Rooms

Retrieves a list of rooms from ClassDo.

```
POST https://connect.mindcloud.co/v2/universal/apps/classDo/actions/list-rooms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClassDo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classDo/actions/list-rooms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "query ListRooms { viewer { rooms(input: { first: 20, orderBy: createdAt_DESC }) { edges { node { id name } } } } }"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classDo/actions/list-rooms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "query ListRooms { viewer { rooms(input: { first: 20, orderBy: createdAt_DESC }) { edges { node { id name } } } } }"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | GraphQL query payload for ClassDo. Default: `query ListRooms { viewer { rooms(input: { first: 20, orderBy: createdAt_DESC }) { edges { node { id name } } } } }`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables` | object | no | Optional GraphQL variables object. Default: `{}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "viewer": {
          "rooms": {
            "edges": [
              {
                "node": {
                  "id": "string",
                  "name": "Ava Chen"
                }
              }
            ]
          }
        }
      },
      "errors": [
        {
          "message": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.viewer.rooms.edges[].node.id` | string |  |
| `data.viewer.rooms.edges[].node.name` | string |  |
| `errors[].message` | string |  |

## Native endpoint

Through the native ClassDo API, this operation is `POST /graphql` (base URL `https://api.classdo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-rooms.md) for the provider-specific parameters and requirements.

