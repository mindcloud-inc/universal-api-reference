# Userback: Update Project

Updates a Userback project.

```
POST https://connect.mindcloud.co/v2/universal/apps/userback/actions/update-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Userback `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userback/actions/update-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "137605"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userback/actions/update-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "137605"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The project ID to update. Example: `137605`. |
| `name` | string | no | The updated project name. Example: `My first project`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | no | The updated project URL. Example: `https://example.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "string",
      "createdBy": 1,
      "id": 1,
      "isArchived": true,
      "name": "Ava Chen",
      "projectType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | string |  |
| `createdBy` | number |  |
| `id` | number |  |
| `isArchived` | boolean |  |
| `name` | string |  |
| `projectType` | string |  |

## Native endpoint

Through the native Userback API, this operation is `PATCH /project/:id` (base URL `https://rest.userback.io/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-project.md) for the provider-specific parameters and requirements.

