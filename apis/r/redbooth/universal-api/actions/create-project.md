# Redbooth: Create Project

Creates a new project in Redbooth.

```
POST https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/create-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Redbooth `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/create-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "organizationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/redbooth/actions/create-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "organizationId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Project name |
| `organizationId` | number | yes | Redbooth organization ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "id": 1,
      "name": "Ava Chen",
      "organization_id": 1,
      "permalink": "https://example.com",
      "project_id": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `id` | number |  |
| `name` | string |  |
| `organization_id` | number |  |
| `permalink` | string |  |
| `project_id` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Redbooth API, this operation is `POST /projects` (base URL `https://redbooth.com/api/3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-project.md) for the provider-specific parameters and requirements.

