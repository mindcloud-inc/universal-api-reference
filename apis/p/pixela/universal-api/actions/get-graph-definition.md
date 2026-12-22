# Pixela: Get Graph Definition

Retrieves a graph definition from Pixela.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixela/actions/get-graph-definition/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pixela `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixela/actions/get-graph-definition/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen",
    "graph_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixela/actions/get-graph-definition/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen",
      "graph_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Pixela username in the request path. |
| `graph_id` | string | yes | Pixela graph identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "description": "string",
      "id": "string",
      "isSecret": true,
      "name": "Ava Chen",
      "publishOptionalData": true,
      "purgeCacheURLs": [
        "https://example.com"
      ],
      "selfSufficient": "string",
      "startOnMonday": true,
      "timezone": "string",
      "type": "string",
      "unit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `description` | string |  |
| `id` | string |  |
| `isSecret` | boolean |  |
| `name` | string |  |
| `publishOptionalData` | boolean |  |
| `purgeCacheURLs` | array<string> |  |
| `selfSufficient` | string |  |
| `startOnMonday` | boolean |  |
| `timezone` | string |  |
| `type` | string |  |
| `unit` | string |  |

## Native endpoint

Through the native Pixela API, this operation is `GET /v1/users/:username/graphs/:graphID/graph-def` (base URL `https://pixe.la`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-graph-definition.md) for the provider-specific parameters and requirements.

