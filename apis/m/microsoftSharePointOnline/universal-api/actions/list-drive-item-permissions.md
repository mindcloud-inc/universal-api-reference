# Microsoft SharePoint Online: List Drive Item Permissions



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/list-drive-item-permissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft SharePoint Online `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/list-drive-item-permissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "driveId": "driveId",
    "itemId": "itemId"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftSharePointOnline/actions/list-drive-item-permissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "driveId": "driveId",
      "itemId": "itemId"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `driveId` | string | yes | Microsoft Graph drive ID. Example: `driveId`. |
| `itemId` | string | yes | Drive item ID. Example: `itemId`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "grantedTo": {},
      "grantedToV2": {},
      "id": "string",
      "inheritedFrom": {},
      "invitation": {},
      "link": {},
      "roles": [
        "string"
      ],
      "shareId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `grantedTo` | object |  |
| `grantedToV2` | object |  |
| `id` | string |  |
| `inheritedFrom` | object |  |
| `invitation` | object |  |
| `link` | object |  |
| `roles` | array<string> |  |
| `shareId` | string |  |

## Native endpoint

Through the native Microsoft SharePoint Online API, this operation is `GET /v1.0/drives/{{driveId}}/items/{{itemId}}/permissions` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-drive-item-permissions.md) for the provider-specific parameters and requirements.

