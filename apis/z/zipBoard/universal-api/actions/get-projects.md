# zipBoard: Get Projects

Retrieves projects from zipBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/get-projects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a zipBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/get-projects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orgId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/get-projects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orgId": "string",
      "orgId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orgId` | string | yes | Organization ID to fetch projects for. |
| `orgId` | string | yes |  |
| `owner` | boolean | no | Return projects where the authenticated user is the owner. |
| `projectId` | string | no | Optional project ID filter. |
| `role` | string | no | Optional role filter: owner, manager, or reviewer. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "Id": "string",
      "isEnabled": true,
      "orgId": "string",
      "projectId": "string",
      "screenCount": 1,
      "taskCount": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `Id` | string |  |
| `isEnabled` | boolean |  |
| `orgId` | string |  |
| `projectId` | string |  |
| `screenCount` | number |  |
| `taskCount` | number |  |
| `title` | string |  |

## Native endpoint

Through the native zipBoard API, this operation is `GET /projects` (base URL `https://app.zipboard.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-projects.md) for the provider-specific parameters and requirements.

