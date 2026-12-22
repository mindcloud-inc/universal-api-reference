# AITable.ai: List Role Units

Retrieves units under a role in AITable.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/list-role-units/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AITable.ai `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/list-role-units/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "spaceId": "string",
    "unitId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aITableai/actions/list-role-units/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "spaceId": "string",
      "unitId": "string"
    },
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
| `spaceId` | string | yes | AITable space ID containing the role. |
| `unitId` | string | yes | AITable role unit ID whose associated units should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pageNum": 1,
      "pageSize": 1,
      "total": 1,
      "units": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pageNum` | number | Current page number. |
| `pageSize` | number | Page size. |
| `total` | number | Total units. |
| `units` | array<object> | Units associated with the role. |

## Native endpoint

Through the native AITable.ai API, this operation is `GET /fusion/v1/spaces/:spaceId/roles/:unitId/units` (base URL `https://aitable.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-role-units.md) for the provider-specific parameters and requirements.

