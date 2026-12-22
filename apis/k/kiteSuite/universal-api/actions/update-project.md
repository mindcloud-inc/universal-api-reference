# KiteSuite: Update Project

Updates an existing project in KiteSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/update-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KiteSuite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/update-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "projectName": "Ava Chen",
    "projectType": "string",
    "projectLead": "string",
    "avatar": "default.png"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/update-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "projectName": "Ava Chen",
      "projectType": "string",
      "projectLead": "string",
      "avatar": "default.png"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Project ID. |
| `projectName` | string | yes | Updated project name. |
| `projectType` | string | yes | Project type. |
| `projectLead` | string | yes | User ID of the project lead. |
| `avatar` | string | yes | Project avatar filename. Default: `default.png`. |
| `favorite` | boolean | no | Whether the project is favorited. |
| `description` | string | no | Updated project description. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "description": "string",
      "favorite": true,
      "key": "string",
      "platform": "string",
      "projectName": "Ava Chen",
      "projectType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `description` | string |  |
| `favorite` | boolean |  |
| `key` | string |  |
| `platform` | string |  |
| `projectName` | string |  |
| `projectType` | string |  |

## Native endpoint

Through the native KiteSuite API, this operation is `PUT /api/v1/project/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-project.md) for the provider-specific parameters and requirements.

