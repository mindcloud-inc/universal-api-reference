# ApptiveGrid: Delete Grid

Deletes an existing grid from ApptiveGrid.

```
POST https://connect.mindcloud.co/v2/universal/apps/apptiveGrid/actions/delete-grid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ApptiveGrid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/apptiveGrid/actions/delete-grid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gridId": "string",
    "spaceId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/apptiveGrid/actions/delete-grid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gridId": "string",
      "gridId": "string",
      "spaceId": "string",
      "spaceId": "string",
      "userId": "string",
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gridId` | string | yes | The ApptiveGrid grid id. |
| `gridId` | string | yes | The ApptiveGrid grid id. |
| `spaceId` | string | yes | The ApptiveGrid space id. |
| `spaceId` | string | yes | The ApptiveGrid space id. |
| `userId` | string | yes | The ApptiveGrid user id. |
| `userId` | string | yes | The ApptiveGrid user id. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ApptiveGrid API returns.

## Native endpoint

Through the native ApptiveGrid API, this operation is `DELETE /api/users/:user_id/spaces/:space_id/grids/:grid_id` (base URL `https://app.apptivegrid.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-grid.md) for the provider-specific parameters and requirements.

