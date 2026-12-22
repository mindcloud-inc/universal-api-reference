# ProjectManager: Retrieve Project Templates

Retrieves project templates from ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-project-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-project-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/retrieve-project-templates/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createDate": "string",
      "defaultView": "string",
      "description": "string",
      "icon": "string",
      "id": "string",
      "isCustom": true,
      "name": "Ava Chen",
      "order": 1,
      "ownerId": "string",
      "previewImage": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createDate` | string |  |
| `defaultView` | string |  |
| `description` | string |  |
| `icon` | string |  |
| `id` | string |  |
| `isCustom` | boolean |  |
| `name` | string |  |
| `order` | number |  |
| `ownerId` | string |  |
| `previewImage` | string |  |
| `title` | string |  |

## Native endpoint

Through the native ProjectManager API, this operation is `GET /api/data/projects/templates` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-project-templates.md) for the provider-specific parameters and requirements.

