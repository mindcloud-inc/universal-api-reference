# TickTick: Get Project By ID

Retrieves a project from TickTick by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/tickTick/actions/get-project-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TickTick `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tickTick/actions/get-project-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tickTick/actions/get-project-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | list<string> | yes | Project identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "closed": true,
      "color": "string",
      "groupId": "string",
      "id": "string",
      "kind": "string",
      "name": "Ava Chen",
      "permission": "string",
      "sortOrder": 1,
      "viewMode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `closed` | boolean |  |
| `color` | string |  |
| `groupId` | string |  |
| `id` | string |  |
| `kind` | string |  |
| `name` | string |  |
| `permission` | string |  |
| `sortOrder` | number |  |
| `viewMode` | string |  |

## Native endpoint

Through the native TickTick API, this operation is `GET /open/v1/project/:projectId` (base URL `https://api.ticktick.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-project-by-id.md) for the provider-specific parameters and requirements.

