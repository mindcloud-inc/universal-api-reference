# pixx.io: List Permission Groups

Retrieves permission groups from your pixx.io workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/list-permission-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pixx.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/list-permission-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/list-permission-groups/run', {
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
| `isAdmin` | boolean | no | Filter admin permission groups. |
| `isExternal` | boolean | no | Filter external permission groups. |
| `isReadOnly` | boolean | no | Filter read-only permission groups. |
| `searchTerm` | string | no | Search permission groups by term. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "permissionGroups": {
        "id": 1,
        "name": "Ava Chen"
      },
      "quantity": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `permissionGroups` | array<object> |  |
| `permissionGroups.id` | number |  |
| `permissionGroups.name` | string |  |
| `quantity` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native pixx.io API, this operation is `GET /permissionGroups` (base URL `https://mindcloudpixx260413.px.media/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-permission-groups.md) for the provider-specific parameters and requirements.

