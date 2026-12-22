# Asana: Create a project template from a project

Creates a project template from a project in Asana.

```
POST https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/create-a-project-template-from-a-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Asana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/create-a-project-template-from-a-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataName": "Ava Chen",
    "dataPublic": true,
    "dataTeam": "string",
    "dataWorkspace": "string",
    "projectGid": "string",
    "data": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/asanaNew/actions/create-a-project-template-from-a-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataName": "Ava Chen",
      "dataPublic": true,
      "dataTeam": "string",
      "dataWorkspace": "string",
      "projectGid": "string",
      "data": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataName` | string | yes |  |
| `dataPublic` | boolean | yes |  |
| `dataTeam` | string | yes |  |
| `dataWorkspace` | string | yes |  |
| `optFields[]` | array<string> | no |  |
| `projectGid` | string | yes | Path parameter: project_gid |
| `data` | object | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "gid": "string",
      "newProjectTemplate": {
        "gid": "string",
        "name": "Ava Chen",
        "resourceType": "string"
      },
      "resourceSubtype": "string",
      "resourceType": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `gid` | string |  |
| `newProjectTemplate.gid` | string |  |
| `newProjectTemplate.name` | string |  |
| `newProjectTemplate.resourceType` | string |  |
| `resourceSubtype` | string |  |
| `resourceType` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Asana API, this operation is `POST projects/:project_gid/saveAsTemplate` (base URL `https://app.asana.com/api/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-a-project-template-from-a-project.md) for the provider-specific parameters and requirements.

