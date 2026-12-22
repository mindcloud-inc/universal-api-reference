# Deepset: Get Query Set

Retrieves a query set from a Deepset workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/deepset/actions/get-query-set/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deepset `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepset/actions/get-query-set/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "querySetId": "string",
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepset/actions/get-query-set/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "querySetId": "string",
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `querySetId` | string | yes | deepset query set ID. |
| `workspaceId` | string | yes | deepset workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "query_set_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `name` | string |  |
| `query_set_id` | string |  |

## Native endpoint

Through the native Deepset API, this operation is `GET /api/v2/workspaces/:workspace_id/query_sets/:query_set_id` (base URL `https://api.cloud.deepset.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-query-set.md) for the provider-specific parameters and requirements.

