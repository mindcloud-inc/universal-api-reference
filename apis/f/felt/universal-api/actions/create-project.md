# Felt: Create Project

Creates a new project in Felt.

```
POST https://connect.mindcloud.co/v2/universal/apps/felt/actions/create-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Felt `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/felt/actions/create-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "visibility": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/felt/actions/create-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "visibility": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Project name. |
| `visibility` | string | yes | Project visibility. Felt docs support workspace or private. |
| `maxInheritedPermission` | string | no | Maximum permission workspace members inherit on workspace-visible projects. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "maps": [
        {}
      ],
      "max_inherited_permission": "string",
      "name": "Ava Chen",
      "type": "string",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Felt project ID. |
| `maps` | array<object> | Maps currently in the project. |
| `max_inherited_permission` | string | Maximum inherited permission for workspace-visible projects. |
| `name` | string | Project name. |
| `type` | string | Returned resource type. |
| `visibility` | string | Project visibility. |

## Native endpoint

Through the native Felt API, this operation is `POST /projects` (base URL `https://felt.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project.md) for the provider-specific parameters and requirements.

