# NetExplorer: Update Trash



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/update-trash-by-trash-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/update-trash-by-trash-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trashId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/update-trash-by-trash-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trashId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trashId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canDownload": true,
      "canEdit": true,
      "canRead": true,
      "canWrite": true,
      "creation": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "modification": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "owner": "string",
      "ownerId": 1,
      "parentId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canDownload` | boolean |  |
| `canEdit` | boolean |  |
| `canRead` | boolean |  |
| `canWrite` | boolean |  |
| `creation` | date |  |
| `id` | number |  |
| `modification` | date |  |
| `name` | string |  |
| `owner` | string |  |
| `ownerId` | number |  |
| `parentId` | string |  |

## Native endpoint

Through the native NetExplorer API, this operation is `PUT /trash/:trashId` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-trash-by-trash-id.md) for the provider-specific parameters and requirements.

