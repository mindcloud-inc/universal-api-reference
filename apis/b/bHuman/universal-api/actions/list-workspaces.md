# BHuman: List Workspaces

Retrieves available account workspaces from BHuman.

```
POST https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BHuman `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bHuman/actions/list-workspaces/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | no | Optional workspace ID filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "result": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "id": 1,
          "name": "Ava Chen",
          "role": "string",
          "token": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z",
          "userId": "string",
          "workspaceId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `result[].createdAt` | date |  |
| `result[].description` | string |  |
| `result[].id` | number |  |
| `result[].name` | string |  |
| `result[].role` | string |  |
| `result[].token` | string |  |
| `result[].updatedAt` | date |  |
| `result[].userId` | string |  |
| `result[].workspaceId` | string |  |

## Native endpoint

Through the native BHuman API, this operation is `GET https://user.bhuman.ai/api/workspace` (base URL `https://studio.bhuman.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

