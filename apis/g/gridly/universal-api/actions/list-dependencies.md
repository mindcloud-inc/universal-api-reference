# Gridly: List Dependencies

Finds dependencies in a specific Gridly view.

```
POST https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-dependencies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gridly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-dependencies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "viewId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gridly/actions/list-dependencies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "viewId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `viewId` | string | yes | The unique identifier of the view whose dependencies you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "sourceColumnId": "string",
      "targetColumnId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Dependency ID. |
| `sourceColumnId` | string | Source column ID. |
| `targetColumnId` | string | Target column ID. |

## Native endpoint

Through the native Gridly API, this operation is `GET /views/:viewId/dependencies` (base URL `https://api.gridly.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dependencies.md) for the provider-specific parameters and requirements.

