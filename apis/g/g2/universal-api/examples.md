# G2 Universal API Examples

These examples use the MindCloud API key and G2 connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Categories

Retrieves categories from G2.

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

Example response:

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

See the full [List Categories action reference](actions/list-categories.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/g2/latest/actions/list-categories).
