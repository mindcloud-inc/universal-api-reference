# Gridly: List Branches

Finds branches in Gridly by grid ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-branches/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gridly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-branches/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "gridId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-branches/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "gridId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `gridId` | string | yes | The unique identifier of the grid whose branches you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "defaultAccessViewId": "string",
      "id": "string",
      "isMaster": true,
      "metadata": {},
      "name": "Ava Chen",
      "recordIdentifierType": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `defaultAccessViewId` | string | Default view ID for the branch. |
| `id` | string | Branch ID. |
| `isMaster` | boolean | Whether the branch is the master branch. |
| `metadata` | object | Branch metadata. |
| `name` | string | Branch name. |
| `recordIdentifierType` | string | Record identifier strategy. |
| `status` | string | Branch status. |

## Native endpoint

Through the native Gridly API, this operation is `GET /branches` (base URL `https://api.gridly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-branches.md) for the provider-specific parameters and requirements.

