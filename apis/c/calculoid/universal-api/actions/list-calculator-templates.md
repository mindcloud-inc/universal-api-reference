# Calculoid: List Calculator Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/list-calculator-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calculoid `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/list-calculator-templates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/list-calculator-templates/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "calcs": [
        {
          "author": true,
          "authorName": "Ava Chen",
          "can": {
            "copy": true,
            "delete": true,
            "edit": true
          },
          "created": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "finished": "string",
          "id": "string",
          "language": "string",
          "modified": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen",
          "private": "string",
          "rating": "string",
          "ratingCount": "string",
          "tags": [
            "string"
          ],
          "username": "Ava Chen"
        }
      ],
      "pg": {
        "current": 1,
        "limit": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calcs[].author` | boolean |  |
| `calcs[].authorName` | string |  |
| `calcs[].can.copy` | boolean |  |
| `calcs[].can.delete` | boolean |  |
| `calcs[].can.edit` | boolean |  |
| `calcs[].created` | date |  |
| `calcs[].description` | string |  |
| `calcs[].finished` | string |  |
| `calcs[].id` | string |  |
| `calcs[].language` | string |  |
| `calcs[].modified` | date |  |
| `calcs[].name` | string |  |
| `calcs[].private` | string |  |
| `calcs[].rating` | string |  |
| `calcs[].ratingCount` | string |  |
| `calcs[].tags[]` | string |  |
| `calcs[].username` | string |  |
| `pg.current` | number |  |
| `pg.limit` | number |  |
| `pg.total` | number |  |

## Native endpoint

Through the native Calculoid API, this operation is `GET /calculators/templates` (base URL `https://api.calculoid.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-calculator-templates.md) for the provider-specific parameters and requirements.

