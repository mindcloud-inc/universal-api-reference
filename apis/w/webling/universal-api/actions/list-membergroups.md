# Webling: List Membergroups



```
POST https://connect.mindcloud.co/v2/universal/apps/webling/actions/list-membergroups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webling `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webling/actions/list-membergroups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webling/actions/list-membergroups/run', {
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
| `filter` | string | no | Filter the membergroup list using Webling query language. |
| `order` | string | no | Sort the membergroup list by property and direction. |
| `format` | string | no | Use full to return full membergroup objects instead of IDs. Default: `full`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "children": {},
      "id": 1,
      "links": {},
      "meta": {},
      "parents": [
        1
      ],
      "properties": {},
      "readonly": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `children` | object |  |
| `id` | number |  |
| `links` | object |  |
| `meta` | object |  |
| `parents` | array<number> |  |
| `properties` | object |  |
| `readonly` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native Webling API, this operation is `GET /membergroup` (base URL `https://{{credentials.instanceDomain}}/api/1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-membergroups.md) for the provider-specific parameters and requirements.

