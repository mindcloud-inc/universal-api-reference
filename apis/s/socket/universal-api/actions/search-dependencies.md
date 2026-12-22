# Socket: Search Dependencies

Finds dependencies used in Socket by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/socket/actions/search-dependencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socket `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socket/actions/search-dependencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socket/actions/search-dependencies/run', {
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
| `purls` | list<string> | no | PURLs to filter results with |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": true,
      "limit": 1,
      "offset": 1,
      "purlFilters": {
        "invalid": [
          "https://example.com"
        ],
        "valid": [
          "https://example.com"
        ]
      },
      "rows": [
        {
          "branch": "string",
          "direct": true,
          "id": "string",
          "name": "Ava Chen",
          "namespace": "Ava Chen",
          "release": "string",
          "repository": "string",
          "type": "string",
          "version": "string",
          "workspace": "string"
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
| `end` | boolean |  |
| `limit` | number |  |
| `offset` | number |  |
| `purlFilters` | object |  |
| `purlFilters.invalid` | array<string> |  |
| `purlFilters.valid` | array<string> |  |
| `rows` | array<object> |  |
| `rows[]` | object |  |
| `rows[].branch` | string |  |
| `rows[].direct` | boolean |  |
| `rows[].id` | string |  |
| `rows[].name` | string |  |
| `rows[].namespace` | string |  |
| `rows[].release` | string |  |
| `rows[].repository` | string |  |
| `rows[].type` | string |  |
| `rows[].version` | string |  |
| `rows[].workspace` | string |  |

## Native endpoint

Through the native Socket API, this operation is `POST /dependencies/search` (base URL `https://api.socket.dev/v0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-dependencies.md) for the provider-specific parameters and requirements.

