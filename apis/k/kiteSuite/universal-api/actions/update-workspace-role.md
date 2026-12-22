# KiteSuite: Update Workspace Role

Updates an existing workspace role in KiteSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/update-workspace-role/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KiteSuite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/update-workspace-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "roleName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuite/actions/update-workspace-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "roleName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Workspace role ID. |
| `roleName` | string | yes | Updated workspace role name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "isDefault": true,
      "roleName": "Ava Chen",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `isDefault` | boolean |  |
| `roleName` | string |  |
| `workspace` | string |  |

## Native endpoint

Through the native KiteSuite API, this operation is `PATCH /api/v1/workspace-role/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-workspace-role.md) for the provider-specific parameters and requirements.

