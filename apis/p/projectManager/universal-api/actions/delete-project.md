# ProjectManager: Delete Project

Deletes an existing project from ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/delete-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/delete-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "11111111-1111-1111-1111-111111111111"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/delete-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "11111111-1111-1111-1111-111111111111"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The unique identifier of the Project to delete Example: `11111111-1111-1111-1111-111111111111`. |
| `hardDelete` | boolean | no | Hard delete project true or false Example: `true`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": {
        "additionalErrors": [
          "string"
        ],
        "message": "string",
        "technicalError": "string"
      },
      "hasError": true,
      "statusCode": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error.additionalErrors` | array<string> |  |
| `error.message` | string |  |
| `error.technicalError` | string |  |
| `hasError` | boolean |  |
| `statusCode` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native ProjectManager API, this operation is `DELETE /api/data/projects/:projectId` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-project.md) for the provider-specific parameters and requirements.

