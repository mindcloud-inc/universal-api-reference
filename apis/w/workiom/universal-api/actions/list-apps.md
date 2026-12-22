# Workiom: List Apps

Retrieves apps from your Workiom workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/workiom/actions/list-apps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Workiom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/workiom/actions/list-apps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/workiom/actions/list-apps/run', {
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
      "items": [
        {
          "creationTime": "2026-05-07T12:00:00.000Z",
          "description": "string",
          "icon": "string",
          "iconUrl": "https://example.com",
          "id": "string",
          "isPublic": true,
          "lastModificationTime": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].creationTime` | date |  |
| `items[].description` | string |  |
| `items[].icon` | string |  |
| `items[].iconUrl` | string |  |
| `items[].id` | string |  |
| `items[].isPublic` | boolean |  |
| `items[].lastModificationTime` | date |  |
| `items[].name` | string |  |

## Native endpoint

Through the native Workiom API, this operation is `GET /api/services/app/Apps/GetAll` (base URL `https://api.workiom.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-apps.md) for the provider-specific parameters and requirements.

