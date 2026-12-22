# Pumble: List User Groups

Retrieves user groups from a Pumble workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-user-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pumble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-user-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pumble/actions/list-user-groups/run', {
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
      "createdBy": "string",
      "description": "string",
      "disabled": true,
      "handle": "string",
      "id": "string",
      "name": "Ava Chen",
      "workspaceId": "string",
      "workspaceUserIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdBy` | string |  |
| `description` | string |  |
| `disabled` | boolean |  |
| `handle` | string |  |
| `id` | string |  |
| `name` | string |  |
| `workspaceId` | string |  |
| `workspaceUserIds` | array<string> |  |

## Native endpoint

Through the native Pumble API, this operation is `GET /listUserGroups` (base URL `https://pumble-api-keys.addons.marketplace.cake.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-groups.md) for the provider-specific parameters and requirements.

