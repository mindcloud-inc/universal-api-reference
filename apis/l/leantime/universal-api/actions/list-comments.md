# Leantime: List Comments



```
POST https://connect.mindcloud.co/v2/universal/apps/leantime/actions/list-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leantime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leantime/actions/list-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "params.module": "project",
    "entityId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leantime/actions/list-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "params.module": "project",
      "entityId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `params.module` | string | yes | The Leantime module name. Default: `project`. |
| `entityId` | number | yes | The target entity id. |
| `params.commentOrder` | number | no | 0 for oldest-first or 1 for newest-first. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commentParent": 1,
      "date": "string",
      "firstname": "Ava",
      "id": 1,
      "lastname": "Chen",
      "moduleId": 1,
      "profileId": "string",
      "rawDate": "string",
      "status": "string",
      "text": "string",
      "userId": 1,
      "userModified": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commentParent` | number |  |
| `date` | string |  |
| `firstname` | string |  |
| `id` | number |  |
| `lastname` | string |  |
| `moduleId` | number |  |
| `profileId` | string |  |
| `rawDate` | string |  |
| `status` | string |  |
| `text` | string |  |
| `userId` | number |  |
| `userModified` | string |  |

## Native endpoint

Through the native Leantime API, this operation is `POST /` (base URL `{{credentials.workspaceUrl}}/api/jsonrpc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-comments.md) for the provider-specific parameters and requirements.

