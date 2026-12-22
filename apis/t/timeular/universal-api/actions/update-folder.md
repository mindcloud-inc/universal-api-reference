# Timeular: Update Folder

Updates an existing folder in your Timeular workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeular/actions/update-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timeular `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeular/actions/update-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "folderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeular/actions/update-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "folderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | string | yes |  |
| `name` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "members": [
        {
          "accessLevel": "string",
          "email": "ava@example.com",
          "id": "string",
          "name": "Ava Chen"
        }
      ],
      "name": "Ava Chen",
      "retiredMembers": [
        {
          "id": "string",
          "name": "Ava Chen"
        }
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `members[].accessLevel` | string |  |
| `members[].email` | string |  |
| `members[].id` | string |  |
| `members[].name` | string |  |
| `name` | string |  |
| `retiredMembers[].id` | string |  |
| `retiredMembers[].name` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Timeular API, this operation is `PATCH /api/v4/folders/:folderId` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-folder.md) for the provider-specific parameters and requirements.

