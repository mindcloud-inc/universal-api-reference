# Xano: List API Groups

Finds API groups in a Xano workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/xano/actions/list-api-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xano `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xano/actions/list-api-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspace_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xano/actions/list-api-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspace_id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspace_id` | number | yes | The Xano workspace ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "curPage": 1,
      "items": [
        {
          "branch": "string",
          "canonical": "string",
          "createdAt": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "docs": "string",
          "guid": "string",
          "id": 1,
          "name": "Ava Chen",
          "swagger": true,
          "updatedAt": "2026-05-07T12:00:00.000Z"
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
| `curPage` | number |  |
| `items[].branch` | string |  |
| `items[].canonical` | string |  |
| `items[].createdAt` | date |  |
| `items[].description` | string |  |
| `items[].docs` | string |  |
| `items[].guid` | string |  |
| `items[].id` | number |  |
| `items[].name` | string |  |
| `items[].swagger` | boolean |  |
| `items[].updatedAt` | date |  |

## Native endpoint

Through the native Xano API, this operation is `GET /api%3Ameta/workspace/:workspace_id/apigroup` (base URL `https://x8ki-letl-twmt.n7.xano.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-api-groups.md) for the provider-specific parameters and requirements.

