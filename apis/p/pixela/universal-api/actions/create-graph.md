# Pixela: Create Graph

Creates a new graph definition in Pixela.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixela/actions/create-graph/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pixela `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixela/actions/create-graph/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen",
    "id": "string",
    "name": "Ava Chen",
    "unit": "string",
    "type": "string",
    "color": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixela/actions/create-graph/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen",
      "id": "string",
      "name": "Ava Chen",
      "unit": "string",
      "type": "string",
      "color": "string"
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
| `id` | string | yes | Graph ID. Must match ^[a-z][a-z0-9-]{1,16}. |
| `name` | string | yes | Graph display name. |
| `unit` | string | yes | Unit for recorded quantities, such as commit or kilogram. |
| `type` | string | yes | Quantity type. Pixela supports int or float. |
| `color` | string | yes | Graph color: shibafu, momiji, sora, ichou, ajisai, or kuro. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isSuccess": true,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isSuccess` | boolean |  |
| `message` | string |  |

## Native endpoint

Through the native Pixela API, this operation is `POST /v1/users/:username/graphs` (base URL `https://pixe.la`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-graph.md) for the provider-specific parameters and requirements.

